# Changelog

# 1.4 (September 5, 2023)

## Bug Fixes
- Fix crash related to login 
- Fix issue with sku text when introductory offers are present
- Eliminate style Brightscript warning

## Maintenance 
- Add `NAMISDK` before all sdk log messages
- Add additional type checking crash guarding

# 1.3 (September 1, 2023)

## New Features
- Added `m.namiCampaignManager.callFunc("registerAvailableCampaignsHandler", m.top, "availableCampaignsHandlerCallback") to a callback when campaign data has been updated
- Added `m.namiPaywallManager.callFunc("registerDeeplinkActionHandler", m.top)` to received deeplink action callbacks

## Bug Fixes
- Fix issue with passing in product groups on certain templates

# 1.2 (August 29, 2023)

- Internal release

# 1.1 (August 28, 2023)

## Enhancements
- Add PAGE_CHANGE events to paywall action handler
- Removed `OnPaywallScreenDismissed`. To dismiss, call `m.namiPaywallManager.callFunc("dismiss")`. Use `registerCloseHandler` on `NamiPaywallManager` to handle paywall close callbacks.
- Updated the sample app  to demonstrate new dismiss behavior

## Bug Fixes
- Resolve crash when trying to launch a campaign before SDK is ready
- Fix to ensure `SHOW_PAYWALL`, `CLOSE_PAYWALL` events are firing
