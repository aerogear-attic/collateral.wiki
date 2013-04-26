20130422 android mtg agenda

# Android 1.0.x (bugfixes, tests, etc)

* CookieStore (AEROGEAR-1120)
* Accept Header (AEROGEAR-1100)
* Remove Auth-Token (AEROGEAR-1135)
* Loaders don't seem to be persisting data across activity resets correctly (AEROGEAR-1139)
* Integration test project and main project in travis (AEROGEAR-1138 / AEROGEAR-1137)
* Integration server which hosts services (ML)
* RecordId annotation does not consider superclasses (AEROGEAR-1160)

# Android 1.1

* Nested Pages (AEROGEAR-1124)
* OTP (AEROGEAR-789)
* Multipart/File Upload (AEROGEAR-1140)
* HttpBasic Authentication (AEROGEAR-1092)
* HttpDigest Authentication (AEROGEAR-1089)

# Android 2.0

* Push
* Sync & Offline
* Accounts Integration
* Notifications
* Analytics and Monitoring/measuring

# Misc

* When do we want to deprecate 2.3.3
    - Passos: I think this will take to happen. We will need that?
    - Summers: I'm not sure.  Google changed how they report their devices numbers, but currently <40% of phones are 2.3.3
    - Passos: We still have a large number of devices 2.3.3. I think we should think about it only when we really need it.
    - Summers: I'm not saying we should drop it when it hits X market share, but it isn't going to be growing and will be collapsing soon.  It is nearly impossible to get a 2.3.3 phone anywhere right now.
    - Passos: +1