================================================================================
DZ SMART SERVICES — COMPREHENSIVE TECHNICAL README
(C Billing System & Flutter Mobile Application)
================================================================================

1. PROJECT OVERVIEW
--------------------------------------------------------------------------------
DZ Smart Services is an integrated multi-service billing system tailored for
daily utilities and services in Algeria, operating in Algerian Dinars (DA).
The project consists of two synchronized components:

  A. C Terminal Billing System (main.c, bill.h, bill.c):
     A modular command-line billing engine built with C structures and
     mathematical/tax calculation functions, generating structured unified
     invoices according to user categories and tariff rules.

  B. Flutter / Dart Mobile Application (dz_smart_services):
     A modern Android application featuring Light/Dark theme switching,
     tri-lingual localization (Arabic, French, English) with dynamic RTL/LTR
     layout direction, local bill persistence via shared_preferences, and
     landscape A4 PDF invoice generation/printing/sharing via pdf and printing.

Brand Identity & Business Rules:
  - Primary Colors: Primary Teal (#156B78 / Dark Teal #0E4A54) and
    Accent Coral (#E85A3C).
  - Customer Categories & Discount Rates:
      1. Regular User (0% discount)
      2. University Student (5% discount)
      3. Dz-Smart-services Staff (10% discount)
  - Supported Services (8 Categories):
      1. Electricity (3-tier progressive tariff + fixed fee + 9% VAT)
      2. Gas (3-tier progressive tariff + fixed fee + 9% VAT)
      3. Water (3-tier progressive tariff + 10% sanitation + fixed fee + 9% VAT)
      4. Phone & Internet (base subscription + extra minutes + speed pack + 19% VAT)
      5. beIN Sports TV (package tier + duration discount + 19% VAT)
      6. Fuel Station (Diesel/Mazut/Unleaded + randomized daily price + 9% VAT)
      7. Transport (Car/Bus/Plane/Train + distance + Standard/VIP class + 9% VAT)
      8. Algerian Restaurant (15 dishes + beverages + optional home delivery + 9% VAT)


================================================================================
2. PART I: C BILLING SYSTEM (main.c, bill.h, bill.c)
================================================================================

2.1 File Architecture & Responsibilities
--------------------------------------------------------------------------------
  - bill.h (Header & Data Structures):
    Defines tariff constants, tax rates, tier thresholds, discount rates,
    service/menu enumerations, data structures (Customer, BillItem, UnifiedBill,
    Dish, Drink), and function prototypes shared across the C modules.

  - bill.c (Core Calculation & Billing Engine):
    Implements all tier-based utility calculations (Electricity, Gas, Water),
    Telecom packages, beIN Sports subscriptions, Fuel pricing, Transport fares,
    Restaurant order totals (including base + per-km delivery fees), VAT
    computations (HT -> VAT -> TTC), category discounts, and invoice formatting.

  - main.c (Entry Point & Interactive CLI):
    Provides the main() execution loop, captures customer details and profile
    category, displays the interactive service menu, invokes calculation
    functions from bill.c, aggregates items into the unified bill, and outputs
    the final invoice summary/file.

2.2 How to Compile and Run the C Program
--------------------------------------------------------------------------------
  Step 1: Verify GCC compiler installation:
    gcc --version

  Step 2: Compile the source files together:
    gcc -Wall -Wextra main.c bill.c -o dz_smart_bill -lm

  Step 3: Run the compiled executable:
    - On Linux / macOS / Git Bash:
      ./dz_smart_bill
    - On Windows (PowerShell / CMD):
      .\dz_smart_bill.exe


================================================================================
3. PART II: FLUTTER / DART MOBILE APP (dz_smart_services)
================================================================================

3.1 Project File Structure & Responsibilities
--------------------------------------------------------------------------------
  pubspec.yaml
    Declares package metadata (v1.0.0+1), SDK constraints, dependencies
    (flutter_localizations, shared_preferences, pdf, printing), dev_dependencies
    (flutter_launcher_icons), asset directory (assets/images/), and adaptive
    Android launcher icon configuration.

  lib/main.dart
    Application entry point. Initializes Flutter bindings, loads saved theme and
    language preferences, instantiates AppSettingsController, and wraps
    MaterialApp in a ListenableBuilder to launch SplashScreen (3s) -> HomeScreen.

  lib/core/app_settings_controller.dart
    Centralized ChangeNotifier managing isDark and langCode state. Updates UI
    immediately via notifyListeners() and persists changes asynchronously using
    unawaited() calls to LocalStorageService.

  lib/core/app_theme.dart
    Defines AppColors constants and Material 3 lightTheme and darkTheme
    configurations (CardThemeData, AppBarTheme, InputDecorationTheme).

  lib/core/app_strings.dart
    Provides localized dictionary strings for Arabic ('ar'), French ('fr'), and
    English ('en') via AppStrings.t(key).

  lib/core/app_routes.dart
    Defines custom page transition animations (smoothSlideFade) combining horizontal
    slide (automatically mirrored for RTL/LTR) and fade transitions.

  lib/models/bill_models.dart
    Defines ServiceKind enum, MenuDish, MenuDrink, BillServiceItem, and
    UnifiedBillData models along with computed financial getters and JSON
    serialization/deserialization methods.

  lib/services/billing_engine.dart
    Pure Dart calculation engine implementing all 8 service formulas, static
    Algerian dishes and drinks menus, discount lookup, and random fuel pricing.

  lib/services/local_storage_service.dart
    Persistence layer backed by SharedPreferences for dark mode flag, language
    code, and JSON-encoded list of saved bills.

  lib/services/pdf_invoice_service.dart
    Generates a landscape A4 PDF document with circular-framed logo, customer
    metadata, itemized service table, HT/VAT/TTC breakdown, discount, and net
    payable amount, then opens the system print/share preview.

  lib/widgets/animated_action_button.dart
    Reusable full-width or compact Material action button supporting custom icons,
    primary (Coral) / secondary (Teal) styling, and disabled states.

  lib/widgets/service_image_card.dart
    Grid card widget displaying each service with custom light/dark gradients,
    circular accented icon, localized title, and active item count badge.

  lib/screens/splash_screen.dart
    Animated 3-second launch screen with pulsing logo container, brand title,
    loading indicator, and smooth fade transition to HomeScreen.

  lib/screens/home_screen.dart
    Main dashboard containing customer info form, category selector, 2-column
    service grid, responsive Wrap subtotal bar, and AppBar actions (Saved Bills,
    Dark/Light toggle, Language selector).

  lib/screens/service_form_screen.dart
    Dynamic input form for Electricity, Gas, Water, Telecom, beIN Sports, Fuel,
    and Transport services with field validation.

  lib/screens/restaurant_screen.dart
    Interactive menu screen for selecting quantities of 15 Algerian dishes and
    beverages, plus optional home delivery toggle and distance input.

  lib/screens/bill_summary_screen.dart
    Displays complete itemized bill preview, item removal, financial totals,
    PDF generation trigger, and local device save button.

  lib/screens/saved_bills_screen.dart
    Lists locally stored bills, allowing users to inspect any saved bill or
    delete records from local storage.

  test/widget_test.dart
    Smoke test verifying that DzSmartServicesApp mounts cleanly and renders the
    'DZ SMART SERVICES' title.


3.2 Detailed Reference of Custom Dart Functions & Methods
--------------------------------------------------------------------------------
  [lib/core/app_settings_controller.dart — AppSettingsController]
  - setDarkMode(bool value):
      Updates _isDark if changed, triggers notifyListeners(), and asynchronously
      persists the setting via LocalStorageService.saveDarkMode(value).
  - toggleDarkMode():
      Toggles the current dark mode state by calling setDarkMode(!_isDark).
  - setLanguage(String code):
      Validates that code is one of ('ar', 'fr', 'en') and differs from current,
      updates _langCode, triggers notifyListeners(), and persists via saveLangCode.

  [lib/core/app_strings.dart — AppStrings]
  - t(String key):
      Retrieves the localized string for key in the active langCode, falling
      back to English ('en') or the raw key if missing.

  [lib/core/app_routes.dart — AppRoutes]
  - smoothSlideFade<T>(Widget page):
      Constructs a PageRouteBuilder combining a direction-aware SlideTransition
      (RTL vs LTR) and FadeTransition.

  [lib/models/bill_models.dart — BillServiceItem & UnifiedBillData]
  - BillServiceItem.toJson() / BillServiceItem.fromJson(Map<String, dynamic>):
      Serializes and deserializes individual service line items for local storage.
  - UnifiedBillData.copyWith(...):
      Returns a new UnifiedBillData instance with updated fields (used when
      removing items from an active bill preview).
  - UnifiedBillData.toJson() / UnifiedBillData.fromJson(Map<String, dynamic>):
      Serializes and deserializes complete bills including nested BillServiceItem lists.

  [lib/services/billing_engine.dart — BillingEngine]
  - _uid():
      Generates a unique microsecond timestamp string ID for each new bill item.
  - discountRateForType(int type):
      Maps customer category ID to discount rate (2 -> 0.05, 3 -> 0.10, else 0.0).
  - calcElectricity(double prevIdx, double currIdx):
      Computes consumption (currIdx - prevIdx), applies 3-tier electricity rates,
      adds fixed fee (120.0 DA) and 9% VAT, and returns a BillServiceItem.
  - calcGas(double prevIdx, double currIdx):
      Computes gas consumption (m3), applies 3-tier gas rates, adds fixed fee
      (100.0 DA) and 9% VAT, and returns a BillServiceItem.
  - calcWater(double prevIdx, double currIdx):
      Computes water consumption (m3), applies 3-tier water rates, adds 10%
      sanitation fee, fixed fee (80.0 DA), and 9% VAT, returning a BillServiceItem.
  - calcTelecom(double minutes, int packageChoice):
      Calculates base phone subscription (500 DA) + overage minutes above 120
      (4 DA/min) + selected internet package (4/8/20 Mbps) + 19% VAT.
  - calcBeinTv(int packChoice, int durationChoice):
      Calculates monthly package rate * duration months, applies multi-month
      discounts (3M: 8%, 6M: 15%, 1Y: 25%) + 19% VAT.
  - generateRandomFuelPrice():
      Generates a random fuel price per liter between 30.0 and 70.0 DA rounded
      down to one decimal place.
  - calcFuel(int fuelType, double liters, double pricePerLiter):
      Computes fuel subtotal (liters * pricePerLiter) + 9% VAT.
  - calcTransport(int mode, double distanceKm, int quality):
      Computes fare (distanceKm * modeRate * comfortMultiplier) + 9% VAT.
  - calcRestaurantOrder({dishQuantities, drinkQuantities, hasDelivery, deliveryDistanceKm}):
      Sums selected dish and drink prices, adds delivery fee (100 DA base +
      25 DA/km) when enabled, applies 9% VAT, and returns a BillServiceItem.

  [lib/services/local_storage_service.dart — LocalStorageService]
  - loadDarkMode() / saveDarkMode(bool value):
      Reads and writes the boolean dark mode preference in SharedPreferences.
  - loadLangCode() / saveLangCode(String code):
      Reads and writes the active language code ('ar', 'fr', 'en').
  - loadSavedBills():
      Reads JSON strings from SharedPreferences and decodes them into UnifiedBillData objects.
  - saveBill(UnifiedBillData bill):
      Inserts or updates a bill by ID at the top of the persisted bills list.
  - deleteBill(String id):
      Removes the bill matching id from SharedPreferences.

  [lib/services/pdf_invoice_service.dart — PdfInvoiceService]
  - _safePdfCategoryLabel(UnifiedBillData bill):
      Maps customerType to clean Latin-script labels for reliable PDF font rendering.
  - printOrShareBill(UnifiedBillData bill):
      Loads assets/images/logo.png, builds a styled A4 landscape PDF document with
      header, circular logo frame, customer info box, service table, and totals box,
      then invokes Printing.layoutPdf().
  - _summaryRow(String label, double ht, double vat, double ttc):
      Helper widget rendering formatted HT, VAT, and TTC figures in the PDF summary card.

  [lib/widgets/service_image_card.dart — ServiceImageCard]
  - _iconFor(ServiceKind kind):
      Returns the Material icon corresponding to each ServiceKind.
  - _gradientFor(ServiceKind kind, bool isDark):
      Returns light or dark mode gradient colors tailored to each service card.
  - _iconAccentFor(ServiceKind kind):
      Returns the accent color for the circular icon badge on each card.

  [lib/screens/home_screen.dart — _HomeScreenState]
  - _categoryLabel(AppStrings s):
      Returns the localized label for the currently selected customer category.
  - _buildCurrentBill(AppStrings s):
      Constructs a UnifiedBillData snapshot from customer text fields (with safe
      fallback defaults) and current _items list.
  - _openService(ServiceKind kind, AppStrings s):
      Navigates to RestaurantScreen or ServiceFormScreen and appends any returned
      BillServiceItem to _items.
  - _countKind(ServiceKind kind):
      Counts how many items of a given ServiceKind exist in _items.
  - _serviceTitle(ServiceKind kind, String lang):
      Returns the localized display title for each service card.

  [lib/screens/service_form_screen.dart — _ServiceFormScreenState]
  - _submit():
      Validates form inputs, invokes the matching BillingEngine calculation method,
      and pops the screen returning the generated BillServiceItem.
  - _numValidator(String? v, {bool allowZero = true}):
      Validates numeric text inputs against null, NaN, infinity, and negative/zero bounds.

  [lib/screens/restaurant_screen.dart — _RestaurantScreenState]
  - _changeDish(int id, int delta) / _changeDrink(int id, int delta):
      Increments or decrements dish/drink item quantities clamped to [0..100].
  - _confirmOrder():
      Ensures at least one dish is selected and delivery distance is valid if
      delivery is toggled on, then calculates the order and returns it to HomeScreen.

  [lib/screens/bill_summary_screen.dart — _BillSummaryScreenState]
  - _removeItem(String id):
      Removes an item from _currentBill and notifies the parent screen callback.
  - _saveLocally():
      Persists _currentBill via LocalStorageService.saveBill and displays a SnackBar.
  - _kvRow(String k, String v):
      Helper widget rendering key-value rows in the totals card.

  [lib/screens/saved_bills_screen.dart — _SavedBillsScreenState]
  - _load():
      Asynchronously loads saved bills from LocalStorageService into state.
  - _delete(String id):
      Deletes a saved bill by ID and refreshes the list.


3.3 How to Build and Run the Flutter Application
--------------------------------------------------------------------------------
  Step 1: Verify Flutter environment:
    flutter doctor

  Step 2: Ensure logo asset is in place:
    Confirm that your logo file is located at:
    assets/images/logo.png

  Step 3: Install packages & generate Android launcher icons:
    flutter pub get
    dart run flutter_launcher_icons

  Step 4: Run tests or debug build:
    flutter test
    flutter run

  Step 5: Build the release APK:
    flutter clean
    flutter pub get
    flutter build apk --release

  Output APK Location:
    build/app/outputs/flutter-apk/app-release.apk
    (Uninstall any previous version on the Android device before installing the
    new release APK to avoid cached icon or UI artifacts.)
================================================================================

MADE BY :
  WAIL BELAIB 
  FARES AYAD
  ANIS CHERIGUI
  ILYAS BOUKRIMA 