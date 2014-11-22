# Current projects:
* MQTT (https://github.com/nightscout/android-uploader/issues/76 and https://github.com/nightscout/cgm-remote-monitor/issues/272)
* Unit tests
 * 	Cgm-remote-monitor (https://github.com/nightscout/cgm-remote-monitor/issues/268)
 * 	Android-uploader (https://github.com/nightscout/android-uploader/issues/75)
 * 	Coverage rates for new and updated code
 * 	Document what unit tests are / how they work / how to do them
* Way to opt in to share data with researchers
 * 	Put preference in now, even before we add the capability (https://github.com/nightscout/android-uploader/issues/73)
* Authorization/authentication (https://github.com/nightscout/cgm-remote-monitor/issues/270)
* Medtronic Uploader (https://github.com/nightscout/android-uploader/issues/77)
* Native Android monitor
 * 	What goes into android-uploader vs. a new monitor app?
* QR code or similar to get connection strings into the uploader (https://github.com/nightscout/android-uploader/issues/74)
* Alarm thresholds (https://github.com/nightscout/cgm-remote-monitor/issues/271)
* Treatment entry apps (Pebble and phone)

# Priorities:
* @bewest: MQTT, Unit tests, Auth, Research opt-in, Alarm thresholds
* @ktind: MQTT, Unit tests, Research opt-in, QR code
* @rnpenguin: MQTT, Native Android monitor app, Unit tests
* @scottleibrand: Medtronic Uploader, Alarm thresholds, Auth, Research opt-in
* @danamlewis: Research opt-in; Auth; treatment entry apps
* @jimsiff: Easier deploy options (Azure and Heroku buttons)
* @trhodeos: MQTT (deltas)

# Backlog:
* Camping mode
* Notifications (SMS / push)
* On initial startup, go straight to settings / install wizard
* Easier deploy options
 * 	Make sure they are compatible with upgrade & support responsibilities
* Native iOS monitor app
* Re-organize D3 code to be modular
* Redesign app to be more responsive
* Android uploader graph UI: webview, or something else?
 *  Don’t hide / cut off data.
* Care portal UI
* Custom alarm plugins
* Android wear
* Improved Google Analyitics
* Activity data