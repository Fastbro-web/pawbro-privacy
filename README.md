# pawbro-privacy
Privacy
<!doctype html>
<html lang="en">
  <head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1" />
    <title>PawBro — Privacy Policy</title>
    <meta
      name="description"
      content="How PawBro handles your pet's data: records stay on your device, there is no account and no PawBro server. Free, with ads from Google AdMob when shown; the ad SDK is never given your records."
    />
    <meta name="robots" content="index, follow" />
    <link rel="canonical" href="https://fastbro-web.github.io/pawbro-privacy/privacy.html" />
    <meta property="og:type" content="website" />
    <meta property="og:title" content="PawBro — Privacy Policy" />
    <meta
      property="og:description"
      content="PawBro keeps your pet's records on your device. Free, supported by Google AdMob advertising; the ad SDK never receives your records."
    />
    <meta property="og:url" content="https://fastbro-web.github.io/pawbro-privacy/privacy.html" />
    <style>
      :root { color-scheme: light dark; }
      * { box-sizing: border-box; }
      body {
        margin: 0;
        padding: 32px 20px 72px;
        font-family: "Nunito", "Segoe UI", system-ui, -apple-system, sans-serif;
        line-height: 1.65;
        color: #24302f;
        background: #f7f9f9;
      }
      main {
        max-width: 720px;
        margin: 0 auto;
        background: #ffffff;
        border: 1px solid #e3ecec;
        border-radius: 16px;
        padding: 32px 28px;
      }
      header {
        background: #e8f4f4;
        border: 1px solid #1b6b6b25;
        border-radius: 14px;
        padding: 18px 20px;
        margin-bottom: 26px;
      }
      h1 { margin: 0 0 6px; font-size: 22px; color: #193636; overflow-wrap: anywhere; }
      header p { margin: 0; font-size: 13px; color: #315e5e; }
      h2 { margin: 30px 0 0; font-size: 16px; color: #193636; overflow-wrap: anywhere; }
      p { margin: 12px 0 0; font-size: 15px; }
      ul { margin: 12px 0 0; padding-left: 22px; }
      li { font-size: 15px; margin-bottom: 6px; }
      a { color: #1b6b6b; overflow-wrap: anywhere; }
      footer {
        margin-top: 36px;
        padding-top: 16px;
        border-top: 1px solid #e8eeee;
        font-size: 13px;
        color: #7b8a89;
      }
      @media (max-width: 420px) {
        body { padding: 16px 10px 48px; }
        main { padding: 20px 14px; border-radius: 12px; }
        header { padding: 14px 14px; }
        h1 { font-size: 20px; }
      }
      @media (prefers-color-scheme: dark) {
        body { background: #101716; color: #dce5e4; }
        main { background: #17201f; border-color: #243130; }
        h1, h2 { color: #eaf4f3; }
        a { color: #7fd1d1; }
        footer { color: #8fa3a1; }
      }
    </style>
  </head>
  <body>
    <!--
      Standalone copy of the in-app Privacy Policy (src/content/privacyPolicy.ts),
      served as a static file so the Play Console has a public URL to point at.
      Keep this file and the TypeScript content module in sync when editing.
      Self-contained on purpose: inline CSS only, no scripts, no relative assets.
    -->
    <main>
      <header>
        <h1>Privacy Policy</h1>
        <p>Last updated: 30 November 2026</p>
      </header>

      <p>
        PawBro is a local-first pet health app. Your records live on your device: there is no account
        to create, no PawBro server that stores them, and PawBro keeps no cloud copy of your pet’s
        data. PawBro is free, and ads — when they are shown — are supplied by Google AdMob, so this
        policy also explains what the ad network handles and what it never sees.
      </p>

      <h2>The short version</h2>
      <p>
        PawBro keeps your pet’s records on your device. We do not operate a backend, do not have an
        account system, and never receive your records. PawBro itself does not collect personal data,
        run analytics, or sell anything to anyone. The app bundles its own typefaces, so the only
        third-party requests PawBro makes are for ads — when they are shown — supplied by Google
        AdMob, which is never given your records. If you have Android’s own device backup switched on, Android
        may include PawBro’s data in that backup and restore it on a new phone — that is your device’s
        feature, under your control, and we cannot read it.
      </p>
      <ul>
        <li>No account, no sign-in, no email address required</li>
        <li>Your pet records stay on your device and are never sent to us or to advertisers</li>
        <li>No analytics or crash-reporting SDKs</li>
        <li>Advertising: ads, when shown, come from Google AdMob, which handles limited technical data to load and measure them — never your records</li>
        <li>Every feature works without a connection; only loading ads needs one</li>
        <li>Free, with no in-app purchases or subscriptions</li>
      </ul>

      <h2>What PawBro stores on your device</h2>
      <p>Everything you enter in PawBro is saved locally on your device. This includes:</p>
      <ul>
        <li>Pet profiles: name, species, breed, date of birth, photo, weight history and notes</li>
        <li>Health records: weight entries, vaccinations, symptoms, medication and treatments you log</li>
        <li>Medications and reminders, including due dates</li>
        <li>Documents and photos you attach to a pet (vet reports, lab results, photos)</li>
        <li>Emergency contacts: names and phone numbers you choose to add</li>
        <li>Optional owner contact for the Pet ID card (phone number and/or home address), only if you fill it in</li>
        <li>App settings: chosen language, units (kg/lb), reminder time and vault/app-lock preferences</li>
      </ul>

      <h2>Where that data is stored</h2>
      <p>
        On Android and iOS, PawBro keeps your records in a SQLite database inside the app’s private
        storage, plus any attached files in the app’s private documents directory. Neither is readable
        by other apps.
      </p>
      <p>
        On the web version, the same data is kept in your browser’s own storage (IndexedDB) on the
        device you used. Clearing your browser data or using a different browser or device means
        starting from an empty app.
      </p>
      <p>
        The web version is also delivered by a hosting provider, which receives what any web server
        receives when you load a page — your IP address, browser type and the page you asked for. That
        is information about the request, not about your records, which stay in your browser.
      </p>
      <p>
        PawBro itself never uploads this data anywhere. There is no PawBro account, and no copy exists
        on a PawBro server. When ads are shown, the advertising SDK is a separate component: it loads
        and measures them, and         PawBro does not give it your records. Your device’s own backup system is described in the next
        section — that is a feature of your phone, not of PawBro.
      </p>

      <h2>Backups and exported files</h2>
      <p>
        PawBro does not run its own backup service. Two separate things are called a “backup”, and they
        work very differently.
      </p>
      <p>
        <strong>Exported files.</strong> Exporting creates a file with the .pawbro extension containing
        your records as readable plaintext. These files are not encrypted, even when the Encrypted Vault
        is switched on, because an exported file has to be restorable on a device that does not have your
        PIN. A backup therefore contains everything you entered — including emergency contacts, any owner
        address on a Pet ID card, and health details. PawBro writes the file to its own private app
        storage — not to shared Documents — and opens the system share sheet, so where it ends up — this
        device, cloud storage, email — and who can open it is your choice. The temporary copy inside
        PawBro is deleted after you share it, or the next time you open the app, and exported files are
        not part of Android’s device backup. Treat it like a paper medical record and keep it somewhere
        you control. Importing a backup reads that file back into PawBro on the current device.
      </p>
      <p>
        <strong>Android device backup.</strong> If you have turned on backup for your device — typically
        “Back up my data” in Android settings, backed by your Google account — Android may copy PawBro’s
        app data into that device backup, and restore it when you set up a new phone. This is a feature
        of Android and Google, controlled entirely by your own settings, and it happens without PawBro
        doing anything.
      </p>
      <p>
        What that device backup contains: your pet records, any documents or photos you attached, your
        settings, and when the Encrypted Vault is on, the encrypted vault database with the wrapped keys
        needed to open your records. It excludes caches, temporary files, and exported backup files
        you created yourself. Nothing needs to be bought again after a restore: PawBro is free, so every
        feature is available on the new device as soon as the restore finishes.
      </p>
      <p>
        How it is protected: the backup is encrypted by the operating system using your device
        lock-screen credential (your PIN, pattern, password or biometric) when you have set one. We have
        no access to that credential and no way to read the backup. If your device has no screen lock,
        Android may not encrypt the backup, so setting one is the single most effective thing you can do
        to protect your records.
      </p>
      <p>
        Two consequences worth knowing. First, turning device backup off in your Android settings stops
        PawBro’s data from being included. Second, if you use the Encrypted Vault, restoring onto a new
        device requires the SAME vault PIN you used before: your records come back encrypted, and the
        key that opens them is unwrapped from that PIN. A different PIN, or a lost recovery code, means
        the restored records cannot be opened by anyone, including us.
      </p>

      <h2>The Encrypted Vault (PIN and biometrics)</h2>
      <p>
        The Encrypted Vault protects the data on your current device. An 8-digit PIN you choose derives
        the encryption key, and your records are stored encrypted from then on; locking the vault closes the
        database and drops the key from memory, so nothing can be read until you unlock. If you enable
        biometric unlock, Face ID or your fingerprint unlocks the same local key on that device.
      </p>
      <p>
        Keys are derived on your device and never leave it. Your PIN is never transmitted or stored in a
        form we could access.
      </p>
      <p>
        The vault protects the data at rest on your device. An Android device backup contains the
        encrypted vault database together with the wrapped key that opens it, so the backup is only as
        strong as your PIN. PawBro derives that wrapping from your 8-digit PIN with 600,000
        PBKDF2-SHA256 iterations and requires 8 digits for new vaults; older 6–7 digit vaults still
        unlock and are upgraded to the stronger settings on the next unlock. Someone who obtains the
        backup and can guess the PIN offline could open the records, which is why a strong PIN and a
        screen lock on the device matter. A 16-character recovery code is provided in case you forget
        the PIN; it unlocks the same records on the same dataset. If you lose the device, uninstall the app, or forget both the PIN and the
        recovery code and have no exported backup, the data cannot be recovered by anyone, including us.
      </p>

      <h2>Advertising</h2>
      <p>
        PawBro is free. Ads, when they are shown, are supplied by Google AdMob (Google LLC and, for
        users in Europe, Google Ireland Limited).
      </p>
      <p>
        When ads are shown, the Google Mobile Ads SDK communicates with Google’s servers to load and
        measure them. It may collect or use device identifiers such as your advertising ID, your IP address, an approximate
        location derived from that IP address, device and app information (for example the device model,
        operating system version and app version), and data about how you interact with ads (for example,
        that an ad was shown or tapped). Google explains how it handles this data in its own privacy
        policy:
        <a href="https://policies.google.com/technologies/partner-sites" rel="noopener noreferrer">https://policies.google.com/technologies/partner-sites</a>
      </p>
      <p>
        Your pet records are not part of this. Pet profiles, health records, weights, vaccinations,
        medications, documents, photos, emergency contacts, vault contents and backups are never shared
        with advertisers or the ad network, and they are never used to choose which ads you see. Ads are
        not targeted using the content of the app.
      </p>
      <p>
        <strong>Consent.</strong> Where the law requires it — in the European Economic Area, the United
        Kingdom and Switzerland — PawBro will ask for your consent before showing personalised ads, and
        any choice you make can be changed later in the app. Elsewhere, you can limit ad personalisation,
        or reset or delete your advertising ID, in your Android settings.
      </p>
      <p>
        <strong>Children.</strong> PawBro is not directed to children, and it is not designed for children
        under 13 (or under 16 where the law sets that age). No ads are knowingly shown to children based
        on their personal data.
      </p>

      <h2>Free app, no in-app purchases</h2>
      <p>
        PawBro is free. Every feature is included, there is nothing to buy, and the app contains no
        in-app purchase, subscription or billing code. PawBro does not contact an app store, does not
        check for an entitlement, and never sees or handles payment information. Ads, when they are
        shown, support the app; they are described above.
      </p>
      <p>
        PawBro’s own features work without an internet connection: records, reminders, exports, care
        packets and the Pet ID card all work with no connection. Ads, when they are shown, are the only
        thing that needs one — if they cannot load, the app still works.
      </p>

      <h2>Device permissions PawBro asks for</h2>
      <p>Each access below is used only for the feature named, and requested when that feature needs it:</p>
      <ul>
        <li>Internet — Android grants this to every app that can load anything online. PawBro uses it only to load ads, when they are shown; your records are never sent over it</li>
        <li>Notifications — to remind you about medication, vaccinations and vet visits you set up. By default a notification shows only a generic PawBro line, so the reminder text does not appear on your lock screen; “Show reminder details in notifications” in Settings turns the details on. You can turn notifications off in your device settings</li>
        <li>Alarms and restart (Android) — so a reminder fires at the time you chose, including after the phone restarts</li>
        <li>Face ID / fingerprint — only if you turn on biometric unlock for the Encrypted Vault</li>
        <li>Camera and photos — PawBro opens your device’s camera or photo picker when you choose to add a picture, and only the file you pick is copied into the app. On Android it requests no camera or photo-library permission of its own</li>
      </ul>

      <h2>Analytics and tracking</h2>
      <p>
        PawBro contains no analytics or crash-reporting SDKs. We do not collect usage data, contacts,
        location or diagnostics ourselves, and we cannot see your records. When ads are shown, the ad SDK
        measures them and may handle the technical data listed above; that is the only tracking in the
        app. Typefaces are bundled with the app, so loading them makes no network request. Uninstalling
        the app removes the data it holds from your device.
      </p>

      <h2>Your choices and rights</h2>
      <p>
        PawBro holds no copy of your records on a server, so there is no account to look up and nothing
        for us to retrieve or delete on your behalf. You control the data directly, in the app.
      </p>
      <p>
        For data that Google handles in connection with ads, Google’s privacy policy and the ad controls
        in your device settings apply; we cannot delete data that Google holds for ad delivery.
      </p>
      <ul>
        <li>See, correct or delete individual records in the app, and export a copy from Settings</li>
        <li>Delete everything at once with “Clear All Data” in Settings, or by uninstalling PawBro</li>
        <li>Change or withdraw any advertising consent in the app, where consent was required; elsewhere, limit ad personalisation or reset or delete your advertising ID in Android settings</li>
        <li>Contact the PawBro developer at <a href="mailto:privacy.appsss@proton.me">privacy.appsss@proton.me</a> with any question or request</li>
      </ul>

      <h2>Deleting your data</h2>
      <p>
        You can delete everything PawBro stores at any time using “Clear All Data” in Settings. It deletes
        your pets, records, reminders, contacts and attachments, the database files that held them
        (including the encrypted copy and its key), any copies left by earlier restores, your settings,
        the Encrypted Vault credentials and recovery material, and the notifications it scheduled. It then
        starts PawBro with a fresh, empty dataset and no vault — you will see onboarding again. Files you
        exported stay where you put them, because they are yours, and deleting those is up to you. To
        remove the app’s private storage from the device as well, uninstall PawBro or clear its storage in
        Android settings. These actions cover the records PawBro holds on your device; they do not reach
        data that Google holds for ad delivery, which is controlled through your ad settings.
      </p>

      <h2>Children</h2>
      <p>
        PawBro is a general-audience app and is not directed to children. It is not designed for children
        under 13 (or under 16 where the law sets that age). Because we collect no personal data from
        anyone, there is no account or server record to delete on request from a child or any other
        user; the ad network’s handling of children’s data is described in the Advertising section.
      </p>

      <h2>Changes to this policy</h2>
      <p>
        If a future version of PawBro changes how data is handled — for example a sync feature or a
        different ad partner — this policy and the app’s store listing would be updated before that
        version is released. This page describes PawBro as it is shipped, and the advertising described
        above; it will be updated before any change takes effect.
      </p>

      <h2>Contact</h2>
      <p>
        For any question about this policy, contact the PawBro developer at
        <a href="mailto:privacy.appsss@proton.me">privacy.appsss@proton.me</a>. This policy is published
        at
        <a href="https://fastbro-web.github.io/pawbro-privacy/privacy.html" rel="noopener noreferrer">https://fastbro-web.github.io/pawbro-privacy/privacy.html</a>.
        Because your records never reach us, we cannot look up, export or delete an individual record
        for you — the export and Clear All Data tools in the app do that.
      </p>

      <footer>Privacy Policy · PawBro · Last updated: 30 November 2026</footer>
    </main>
  </body>
</html>
