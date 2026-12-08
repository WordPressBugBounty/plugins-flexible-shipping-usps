=== Shipping Live Rates for USPS for WooCommerce ===

Contributors: octolize,grola,sebastianpisula
Tags: usps, usps rates, usps shipping, usps woocommerce, usps live rates
Requires at least: 5.7
Tested up to: 7.2
Stable tag: 4.0.0
Requires PHP: 7.4
License: GPLv3 or later
License URI: http://www.gnu.org/licenses/gpl-3.0.html

Offer USPS shipping methods with real-time rates. Show dynamic prices at WooCommerce cart and checkout based on weight and destination.

== Description ==

= The best free plugin to display the USPS live rates in your WooCommerce store =

Use this free USPS Live Rates plugin for WooCommerce to offer your customers the USPS shipping options for domestic and international shipping. Save time: enter your USPS credentials and set everything up in your shop effortlessly in just 5 minutes

[youtube https://www.youtube.com/watch?v=jpSO6suEZaQ]

A connection with the USPS API allows you to display real-time prices based on the products’ weight, shop location, and delivery destination.

**Upgrade to USPS WooCommerce Live Rates PRO**
Get the priority e-mail support and the access to all advanced PRO features – upgrade to [USPS WooCommerce Live Rates PRO now →](https://octol.io/usps-repo-upgrade)

= Fully compatible with the latest USPS API =

This plugin works seamlessly with the current USPS API platform, ensuring uninterrupted service even as USPS phases out the legacy Web Tools APIs.

= Features =

* Automatic shipping costs calculation and displaying the USPS live rates in the cart and checkout
* Domestic and international USPS services’ support
* USPS services’ shipping cost calculation based on the cart weight and the shipping destination
* USPS Commercial Pricing support
* Limiting services only to those available for the customer’s address
* Manual USPS services limiting and the possibility to choose which services should be displayed
* Possibility to set the fixed fallback amount in case no USPS rates were returned
* Free shipping over the amount threshold
* Possibility to add shipment insurance
* Dedicated debug mode for easy troubleshooting
* AI-powered chat assistant with optional handoff to human support

= PRO Features =

* Automatic multiple products box packing algorithm based on their weight and volume
* Possibility to define custom boxes used for shipping and specify their size, weight, and padding
* Fixed and percentage handling fees or discounts for USPS rates
* Custom Origin allowing to use the different shipper’s address than the default defined in the WooCommerce settings
* Multi-currency support

[Upgrade to PRO now →](https://octol.io/usps-repo-upgrade)

= Available Domestic USPS Services =

* First-Class Mail
* First-Class Package Service
* Priority Mail
* Priority Mail Express
* Standard Post
* Media Mail
* Library Mail
* Ground Return Service

= Available International USPS Services =

* First-Class Mail
* First-Class Package International Service
* Priority Mail International
* Priority Mail Express International
* Global Express Guaranteed
* USPS GXG

= Actively developed and supported =

Over **250.000 WooCommerce stores worldwide** use our plugins. We constantly develop them, earning the reputation of authors of stable and high-quality solutions. We are also praised for providing excellent technical support. Join the community of our satisfied plugin users: bet on quality, and let our plugins do the rest.

= The power of Table Rate =

The USPS Live Rates plugin for WooCommerce is now compatible with [Flexible Shipping](https://wordpress.org/plugins/flexible-shipping/) – the most powerful Table Rate shipping plugin for WooCommerce. This provides greater control over delivery costs and allows you to take advantage of both live rates and condition-based shipping costs.

You can now combine the prices from the USPS Live Rates plugin with costs calculated based on price and weight.  Moreover, when using [Flexible Shipping PRO](https://octol.io/fs-repo-up), you get access to **15+ conditions**, such as shipping class or product categories. Try for free with [Flexible Shipping](https://wordpress.org/plugins/flexible-shipping/)

= Conditional Shipping Methods =

Extend the default functionalities and **conditionally display or hide the USPS shipping methods** in your WooCommerce store with the Conditional Shipping Methods plugin. Define the rules when the specific shipping methods should be available to pick by your customers and when not to.

Hide the USPS shipping methods based on numerous conditions:

* Product (Product, Product tag, Product category, Shipping class)
* Cart (Cart total weight, Cart total value)
* Destination & Time (Day of the week, Time of the day, Location)
* Other shipping methods and shipping methods with zero cost.

[Buy Conditional Shipping Methods now →](https://octol.io/csm-repo-usps)

= Docs =

View the dedicated [USPS WooCommerce Live Rates documentation →](https://octol.io/usps-repo-docs)

= Why should you choose our USPS WooCommerce Live Rates plugin as a shipping integration in your shop? =

Our USPS for WooCommerce plugin is a free USPS integration that allows you to display live rates for USPS services in your shop. It combines the powerful and useful features with USPS quality and reliability as a world-renowned trademark. Trust our experience and move your business forward with our latest plugin

= Interested in plugin translations? =

We are actively looking for contributors to translate this and [other Octolize plugins](https://profiles.wordpress.org/octolize/#content-plugins). Each supported language tremendously helps store owners to conveniently manage shipping operations.

Your translations contribute to the WordPress community at large. Moreover, **we’re glad to offer you discounts** for our PRO plugins and establish long-term collaboration. If you have any translation-related questions, please email us at translations@octolize.com.

Head over here and help us translate this plugin:
[https://translate.wordpress.org/projects/wp-plugins/flexible-shipping-usps/](https://translate.wordpress.org/projects/wp-plugins/flexible-shipping-usps/)

== Installation	 ==

This plugin can be easily installed like any other WordPress integration by following the steps below:

1. Download and unzip the latest zip file release.
2. Upload the entire plugin directory to your **/wp-content/plugins/** path.
3. Activate the plugin using the **Plugins** menu in WordPress sidebar menu.

Optionally you can also try to upload the plugin zip file using **Plugins &rarr; Add New &rarr; Upload Plugin** option from the WordPress sidebar menu. Then go directly to point 3.

== Frequently Asked Questions ==

= How can I configure USPS services? =
To determine which USPS services should be available for the customers to choose, use the **Services: Enable the services custom settings** option and select from the Services Table the ones you want to be displayed.

== Screenshots ==

1. USPS general settings
2. Adding a new USPS Live Rates shipping method
3. USPS Live Rates shipping methods added within a shipping zone
4. USPS shipping method settings
5. USPS custom services' settings
6. USPS Live Rates shipping methods in the cart

== Changelog ==

= 4.0.0 - 2026-11-07 =
* Fixed missing USPS REST API shipping rates for orders split into packages with different weights.
* Fixed missing USPS live rates for domestic destinations with a ZIP+4 code, including Guam.

= 3.6.4 - 2026-12-01 =
* Added support for WordPress 7.2
* Added support for WooCommerce 11.4

= 3.6.3 - 2026-10-27 =
* Added support for WooCommerce 11.3

= 3.6.2 - 2026-10-19 =
* Fixed an issue where invalid USPS API responses could result in $0.00 shipping rates.

= 3.6.1 - 2026-10-13 =
* Improved the contrast of the USPS PRO purchase link on the Plugins screen

= 3.6.0 - 2026-09-28 =
* Redesigned the USPS PRO upgrade box in general settings and shipping method settings
* Updated dependencies

= 3.5.5 - 2026-09-21 =
* Added support for WooCommerce 11.2

= 3.5.4 - 2026-09-04 =
* Added support for WooCommerce 11.1

= 3.5.3 - 2026-08-19 =
* Added support for WordPress 7.1
* Updated the USPS Live Rates PRO link and added a five-star rating link to the Plugins screen.

= 3.5.2 - 2026-08-11 =
* Updated readme

= 3.5.1 - 2026-07-20 =
* Added support for WooCommerce 11.0

= 3.5.0 - 2026-07-13 =
* Added an AI chat assistant to USPS settings

= 3.4.0 - 2026-06-15 =
* Updated USPS shipping service library to add default REST API service settings

= 3.3.4 - 2026-06-08 =
* Added support for WooCommerce 10.9

= 3.3.3 - 2026-05-18 =
* Added support for WordPress 7.0

= 3.3.2 - 2026-05-11 =
* Added support for WooCommerce 10.8

= 3.3.1 - 2026-03-30 =
* Added support for WooCommerce 10.7

= 3.3.0 - 2026-03-23 =
* Added support for WordPress 7.0
* Fixed missing fees in USPS rates pricing

= 3.2.6 - 2026-02-24 =
* Added support for WooCommerce 10.6

= 3.2.5 - 2026-01-20 =
* Added support for WooCommerce 10.5

= 3.2.4 - 2025-12-02 =
* Added support for WordPress 6.9

= 3.2.3 - 2025-11-25 =
* Added support for WooCommerce 10.4

= 3.2.2 - 2025-10-06 =
* Added support for WooCommerce 10.3

= 3.2.1 - 2025-09-25 =
* Added description in shipping method settings

= 3.2.0 - 2025-08-25 =
* Changed the notice type in debug mode

= 3.1.1 - 2025-08-11 =
* Added support for WooCommerce 10.2

= 3.1.0 - 2025-07-31 =
* Added WebTools API deprecation notice

= 3.0.7 - 2025-06-23 =
* Added support for WooCommerce 10.0

= 3.0.6 - 2025-06-09 =
* Added CSAT in shipping method settings

= 3.0.5 - 2025-04-23 =
* Added support for WordPress 6.8
* Added support for WooCommerce 9.9

= 3.0.4 - 2025-03-10 =
* Added support for WooCommerce 9.8

= 3.0.3 - 2025-01-27 =
* Added support for WooCommerce 9.7

= 3.0.2 - 2025-01-20 =
* Added support for WooCommerce 9.6

= 3.0.1 - 2024-12-09 =
* Fixed translations loading

= 3.0.0 - 2024-11-19 =
* Added support for USPS REST API

= 2.0.1 - 2024-11-18 =
* Added support for WooCommerce 9.5

= 2.0.0 - 2024-10-22 =
* Added Flexible Shipping Rules Table fields

= 1.11.0 - 2024-10-18 =
* Added support for WordPress 6.7
* Added support for WooCommerce 9.4
* Fixed MailType in WebTools API
* Added content value

= 1.10.3 - 2024-06-02 =
* Added support for WooCommerce 9.0

= 1.10.2 - 2024-05-09 =
* Added support for WooCommerce 8.9

= 1.10.1 - 2024-04-25 =
* Added support for WooCommerce 8.8

= 1.10.0 - 2024-03-18 =
* Added support for WordPress 6.5
* Obfuscate sensitive data in logs

= 1.9.4 - 2024-03-12 =
* Fixed AJAX permissions check in deactivation form

= 1.9.3 - 2024-03-10 =
* Fixed AJAX nonce check in op-in form

= 1.9.2 - 2024-03-07 =
* Added support for WooCommerce 8.7
* Fixed insurance for domestic shipments
* Fixed missing opt-in permission check

= 1.9.1 - 2024-02-05 =
* Added support for WooCommerce 8.6

= 1.9.0 - 2024-01-29 =
* Added API password to settings and API requests

= 1.8.2 - 2024-01-22 =
* Added support for WooCommerce 8.5

= 1.8.1 - 2023-12-12 =
* Added support for WooCommerce 8.4

= 1.8.0 - 2023-11-30 =
* Added AS, GU, MP, VI, MH, FM, PW as domestic shipment

= 1.7.1 - 2023-11-07 =
* Added support for WordPress 6.4
* Added support for WooCommerce 8.3

= 1.7.0 - 2023-10-16 =
* Added Puerto Rico as domestic shipments in US

= 1.6.4 - 2023-10-04 =
* Added support for WooCommerce 8.2

= 1.6.3 - 2023-09-06 =
* Added support for WooCommerce 8.1

= 1.6.2 - 2023-08-07 =
* Added support for WordPress 6.3

= 1.6.1 - 2023-08-03 =
* Added support for WooCommerce 8.0

= 1.6.0 - 2023-07-12 =
* Added Ground Advantage services:
	* 4058: USPS Ground Advantage HAZMAT
	* 1058: USPS Ground Advantage
	* 2058: USPS Ground Advantage Hold For Pickup
	* 6058: USPS Ground Advantage Parcel Locker
	* 4096: USPS Ground Advantage Cubic HAZMAT
	* 1096: USPS Ground Advantage Cubic
	* 2096: USPS Ground Advantage Cubic Hold For Pickup
	* 6096: USPS Ground Advantage Cubic Parcel Locker

= 1.5.6 - 2023-07-04 =
* Added support for WooCommerce 7.9
* Added Shipping Extensions tab
* Added prefixed Psr libraries

= 1.5.5 - 2023-06-12 =
* Added support for WooCommerce 7.8

= 1.5.4 - 2023-05-18 =
* Fixed API settings description

= 1.5.3 - 2023-05-10 =
* Added support for WooCommerce 7.7

= 1.5.2 - 2023-03-28 =
* Added support for WordPress 6.2

= 1.5.1 - 2023-03-25 =
* Added list of services to readme

= 1.5.0 - 2023-03-02 =
* First Class shipping services
* Added support for WooCommerce 7.5

= 1.4.3 - 2023-02-07 =
* Added support for WooCommerce 7.4

= 1.4.2 - 2023-01-19 =
* Fixed custom services in shipping zones without locations

= 1.4.1 - 2023-01-09 =
* Added support for WooCommerce 7.3
* Updated libraries

= 1.4.0 - 2022-11-28 =
* Added the WooCommerce High-Performance Order Storage (HPOS) compatibility declaration
* Added support for WooCommerce 7.2

= 1.3.0 - 2022-10-24 =
* Added support for WordPress 6.1
* Added support for WooCommerce 7.1
* Updated Octolize tracker

= 1.2.4 - 2022-10-04 =
* Added support for WooCommerce 7.0
* Fixed weight calculation

= 1.2.3 - 2022-09-22 =
* Fixed post code length

= 1.2.2 - 2022-09-15 =
* Added support for WooCommerce 6.9

= 1.2.1 - 2022-08-08 =
* Added support for WooCommerce 6.8

= 1.2.0 - 2022-07-11 =
* Added rates cache

= 1.1.5 - 2022-06-29 =
* Added support for WooCommerce 6.7

= 1.1.4 - 2022-06-06 =
* Added support for WooCommerce 6.6

= 1.1.3 - 2022-05-16 =
* Added support for WordPress 6.0
* Added support for WooCommerce 6.5
* Fixed errors handling on empty API response

= 1.1.2 - 2022-04-20 =
* Added support for WooCommerce 6.4
* Fixed empty packages warnings

= 1.1.1 - 2022-03-02 =
* Added support for WooCommerce 6.3

= 1.1.0 - 2022-02-08 =
* Added rating petition

= 1.0.6 - 2022-01-27 =
* Added support for WordPress 5.9
* Added support for WooCommerce 6.2

= 1.0.5 - 2022-01-11 =
* Added support for WooCommerce 6.1

= 1.0.4 - 2021-12-14 =
* Added support for WooCommerce 6.0

= 1.0.3 - 2021-11-15 =
* Fixed Api Connection Status checker

= 1.0.2 - 2021-11-08 =
* Added support for WooCommerce 5.9
* Fixed services settings

= 1.0.1 - 2021-10-25 =
* Commercial Rate settings moved to Rate Adjustments section

= 1.0.0 - 2021-10-22 =
* First release!
