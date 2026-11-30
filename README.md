# veilsoft. / Android
A separate local audio player based on the original Veilradio 1.23 source.
Vailed restores the original frameless floral wallpaper. Signal Dissolves adds liquid-green transparent transport icons. Other retained visual forms: HYAL, Console, Tube label, Organza, Instrument, Membrane, Closure, Falling Petals, Vitrine/Lacuna, Folio, Fervor and Approach. The cabinet offers Specimen Register and Refracted Flow, and the archive offers Track Register and Suspended Spiral. Auto, portrait, landscape view lock options are in Layout settings.

## Build
JDK 17, Android SDK 35, Gradle 8.10.2: `gradle assembleDebug`. The GitHub Actions Android test APK workflow builds and uploads the separate debug APK. Test builds use a disposable debug certificate; they are not production updates. Use a privately backed-up permanent Veilsoft signing key for release (VEILSOFT_KEYSTORE, VEILSOFT_STORE_PASSWORD, VEILSOFT_KEY_ALIAS, VEILSOFT_KEY_PASSWORD). Never commit keys or passwords. No migration from existing Veilradio is performed.
