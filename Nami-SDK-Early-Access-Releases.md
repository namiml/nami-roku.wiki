# Changelog

# Build 12 (September 1, 2023)

## New Features
- Add `registerAvailableCampaignsHandler` to `NamiCampaignManager`
- Add `registerDeeplinkActionHandler` to `NamiPaywallManager`
- Paywall template support for determining whether to disable a product button if it is a currently purchased plan

## Bug Fixes
- Fix issue with passing in product groups on certain templates

# Build 11 (August 28, 2023)

## Enhancements
- Add PAGE_CHANGE events to paywall action handler
- Removed `OnPaywallScreenDismissed`. To dismiss, call `m.namiPaywallManager.callFunc("dismiss")`. Use `registerCloseHandler` on `NamiPaywallManager` to handle paywall close callbacks.
- Updated the sample app  to demonstrate new dismiss behavior

## Bug Fixes
- Resolve crash when trying to launch a campaign before SDK is ready
- Fix to ensure SHOW_PAYWALL, CLOSE_PAYWALL events are firing

# Build 10 (August 24, 2023)

# Changelog

## Enhancements
- Add `registerRestoreHandler`
- Add example Roku payment flow for paywall-only customers.
- Internal improvements

# Build 9 (August 23, 2023)

# Changelog

## Enhancements
- Support for paywalls that support text and styling based upon product eligibility
- Support for paywalls that detect currently purchased product
- Advanced scrolling for templates that need it
- Adds loading indicator on product buttons
- Various internal improvements

# Build 8 (August 2, 2023)

# Changelog

## New Features
- Support multi-page paywalls
- Support anonymous mode

## Enhancements
- Various internal improvements

# Build 7 (July 25, 2023)

# Changelog

## Enhancements
- Various internal improvements
- Initial support for upcoming TV templates
- Sample app improvements tabs added 
- Added `isUseDummyProducts` in config of sdk for testing when no products available, etc.

# Build 6 (Jul 5, 2023)

# Changelog

## New Features
- Support Nami's paywall & transaction reporting APIs

## Enhancements
- General optimizations and enhancements

# Build 5 (Jun 23, 2023)

# Changelog

## New Features
- Support initial config
- Support for additional paywall templates

## Enhancements
- Implements API caching layer
- General optimizations and enhancements

# Build 4 (Jun 14, 2023)

# Changelog

## New Features
- Support for launch context
- Implements paywall action handler callbacks

# Build 3 (Jun 12, 2023)

# Changelog

## Bugfix
- Fix missing logout definition

# Build 2 (Jun 9, 2023)

# Changelog

## New Features
- Support for campaign launch handler
- Implements font manager for loading remote and local font resources

# Build 1 (Jun 2, 2023)

# Changelog

## New Features
- Support for launching paywalls via the NamiCampaignManager
- Supports Nami API calls including device registration flow, campaigns, paywalls, and products
