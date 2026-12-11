# Register the minicart inline script with the Hyvä CSP

- Date: 2026-12-11
- Status: Accepted

## Context
The template `view/frontend/templates/script/fix-minicart-link.phtml` printed a plain inline `<script>` without a nonce or hash. Under a strict Content Security Policy (`script-src` without `unsafe-inline`), as used by Hyvä on the checkout, the browser blocks this script. Clicking the minicart icon then no longer redirects to the cart page. `Yireo_CspUtilities` (loaded via `LokiCheckout_Core`) does not cover this block, because it only rewrites scripts in blocks flagged with the `csp_utilities` argument or listed in its allowlist.

## Decision
The template now calls `$hyvaCsp->registerInlineScript()` (`Hyva\Theme\ViewModel\HyvaCsp`) right after the script. Hyvä adds a hash to the CSP header on full-page-cached pages and a nonce otherwise. This is the native Hyvä mechanism, and `hyva-themes/magento2-theme-module` is already a dependency. No dependency on `Yireo_CspUtilities` was added, because a bare dependency would not change any behavior.

The script also reads `event.detail?.isOpen`, so a `toggle-cart` event dispatched without a `detail` no longer throws a TypeError.

## Consequences
- Backward compatibility: none
- Templates and layout: `view/frontend/templates/script/fix-minicart-link.phtml` changed (`@version 1.1.1`). Theme overrides of this template must add `$hyvaCsp->registerInlineScript()` themselves.
- Behavior: the minicart redirect also works when the checkout runs under a strict CSP.

## Upgrade notes
If you override `LokiCheckout_Hyva::script/fix-minicart-link.phtml` in your theme, add `<?php $hyvaCsp->registerInlineScript(); ?>` after the closing `</script>` tag.
