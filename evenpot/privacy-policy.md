# Privacy Policy / Datenschutzerklärung

---

## English

**Last updated: January 2027**

### 1. Data Controller

This app is developed and operated by:

**Marcel Ablasser**<br>
Klosterwiesgasse 107a, 8010 Graz<br>
Austria

Email: service@mab-software.at<br>
Imprint: [mab-software.github.io/imprint](https://mab-software.github.io/imprint)

### 2. Overview

Evenpot splits shared expenses within groups, such as a trip or a flat share, and shows who owes whom.

**Everything you enter stays on your device, encrypted, and is never transmitted to us.** There is no account, no cloud and no advertising. Data leaves your device only when you share a group's report yourself (section 3.3) and, each only if you allow it, when the app fetches an exchange rate (section 3.4), sends a crash report (section 3.5) or sends usage statistics (section 3.6).

### 3. Data We Process

#### 3.1 Groups and expenses

The app stores what you enter: group names, the names of the group members, expense descriptions, amounts, currencies, dates, who paid and how each expense is split, and payments between members. Group members are usually other people; please only enter what they would expect to be shared within the group.

On first start the app adds three example groups with made-up names and amounts, so you can see how it works. They stay on your device like your own groups; you can delete them or restore them in App settings.

#### 3.2 Your name and which member you are

If you enter your name in the app settings, it is added to new groups as a member. For each group, the app also remembers which member is you, and the names you were that member under, so it can recognise you in a group someone shares with you. This stays on your device and is never part of a shared report.

All of this is stored only in a local database on your device, encrypted with SQLCipher; the key is generated on your device and kept in its secure keystore (Android Keystore, iOS Keychain).

#### 3.3 Sharing a group's report (optional)

When you tap "Share", the app creates a PDF report of the group with the member names, expense descriptions, amounts and dates, and hands it to the app you choose in your device's share menu. The PDF also contains the same group as data, so another Evenpot can import it: in addition, a random identifier of the group (no device or user identifier), the exact split, the currencies and the exchange rates used. We are not involved in this transfer and have no access to it. The file is written to the app's private temporary storage only for the share and deleted afterwards.

When you open a report with Evenpot, or share one to it, the group it contains is stored on your device; a group you already have is replaced, and its earlier state is kept as an earlier version you can restore.

#### 3.4 Exchange rates (optional, with your permission)

For groups with expenses in several currencies, the app can convert them using daily exchange rates from **Frankfurter** (frankfurter.dev), a free, open-source service that publishes the rates of the European Central Bank and other central banks. The app asks you once before the first request, and you can change your answer at any time in **App settings → Fetch exchange rates**; it is off until you allow it.

Each request contains only the two currency codes and the date. No names, amounts or other content of your groups are sent. Fetched rates are stored with the group on your device.

Like every server on the internet, Frankfurter receives your device's IP address with the request. Frankfurter is operated by **Line of Flight B.V.** (company@lineofflig.ht). According to the operator, its server is in the EU and keeps no request logs; only a malformed request can leave an IP address in a small, rotating error log. **Cloudflare, Inc.** (USA) sits in front of the server for caching and protection against attacks and processes the IP address for that, possibly outside the EU. Cloudflare states that it is certified under the EU-U.S. Data Privacy Framework, for which the European Commission adopted an adequacy decision, and relies on the EU Standard Contractual Clauses otherwise.

#### 3.5 Crash reports (optional, with your permission)

To find and fix errors, the app can send crash reports using **Sentry** (Functional Software, Inc., USA). This is **off until you allow it**: the app asks you once, together with usage statistics, and you can change your answer at any time in **App settings → Privacy**. Until you allow it, the crash reporting library is not even started, and nothing is collected.

If you allow it:
- A report contains only technical information: the error type and where in the app's code it happened (stack trace), the app version, the device model, the operating system version and the app's state (for example whether it was in the foreground). **No groups, member names, amounts or other content you entered are included**: the error texts and messages, which could quote such content, the user and log entries are removed on your device before sending, and no screenshots are taken.
- A report is sent only when an error occurs; there is no usage or session data. A report that cannot be sent at once, for example while you are offline, waits in the app's private cache until it is sent; switching reports off deletes it.
- Like every server on the internet, Sentry receives your device's IP address with a report; the app does not send it as user data, and Sentry is set not to store IP addresses. From the IP address, Sentry derives an approximate location (city and country), which it stores with the report.
- Reports are stored and processed on Sentry's servers in the EU (`de.sentry.io`), on our behalf under a data processing agreement (Art. 28 GDPR). Should Sentry access them from outside the EU, for example for support or security, this is covered by the EU-U.S. Data Privacy Framework and the EU Standard Contractual Clauses in Sentry's data processing agreement (Art. 45 and 46 GDPR).

#### 3.6 Usage statistics (optional, with your permission)

To see which features are used, the app can send usage statistics using **Aptabase**. This is **off until you allow it**: the app asks you once, together with crash reports, and you can change your answer at any time in **App settings → Privacy**. Until you allow it, the statistics library is not started.

If you allow it:
- The app sends these events, each without any further details unless noted:
  - the app was started (`app_started`) and, as a second event, a rough number of your groups, examples not counted (`groups_loaded`): 0, 1–5, 6–20 or more than 20;
  - a group was created (`group_created`), an expense was added (`expense_added`) or a payment between members was recorded (`repayment_added`);
  - the share menu was opened with a group's report (`report_shared`), or a report was imported (`report_imported`);
  - fetching exchange rates was allowed (`rates_allowed`) or declined (`rates_declined`) when the app asked;
  - an earlier version of a group was restored (`version_restored`).

  **No group names, member names, amounts, descriptions or other content you entered are ever included.**
- With each event Aptabase receives the time, the app version and build number, the operating system and its version, the language and region setting (for example `de_AT`), whether it is a debug build and the version of the Aptabase library, plus a random session identifier that changes after an hour without use. There is no persistent device or user identifier, so events cannot be linked to you or your device across days.
- Like every server on the internet, Aptabase receives your device's IP address and the user agent of the request. According to Aptabase, it uses them only in memory and does not store them: it derives your country and region (no finer location), which it stores with the events, and a pseudonymous identifier for the day, a keyed hash whose key changes every 24 hours and is deleted within 48 hours, so that events of different days cannot be connected.
- Aptabase processes the data on servers in the EU, on our behalf under a data processing agreement (Art. 28 GDPR).
- Events not sent yet are kept only in the app's memory; switching statistics off discards them. Only a batch already on its way at that moment can still arrive.

#### 3.7 App settings

Your settings, such as whether exchange rates may be fetched or crash reports and usage statistics sent, are stored in the same encrypted database on your device.

### 4. Permissions

| Permission | Purpose |
|------------|---------|
| Internet (INTERNET) | Only to fetch exchange rates (section 3.4), send crash reports (section 3.5) and send usage statistics (section 3.6), each if you allowed it |

The app requests no other permissions. It reads a report you open with it or share to it, without access to your other files.

### 5. Legal Basis (GDPR)

- **Art. 6(1)(b) GDPR — Performance of a contract:** storing and calculating your groups is the app's function you chose to use.
- **Art. 6(1)(a) GDPR — Consent:** exchange rates are fetched (section 3.4), crash reports sent (section 3.5) and usage statistics sent (section 3.6) only after you allowed each; you can withdraw each at any time in the app settings.

The data you enter about other people is processed by you for your own private purposes.

### 6. Data Retention

Your data stays on your device until you delete it in the app (a group with all its data, its earlier versions and exchange rates), or uninstall the app. We have no access to it and cannot delete it on your behalf. Frankfurter and Cloudflare keep IP addresses under their own rules (section 3.4). Sentry deletes crash reports automatically after at most 90 days (section 3.5). Aptabase keeps usage statistics for up to 5 years; as they cannot be linked to you, they cannot be deleted on request (section 3.6).

### 7. Data Sharing

We do not receive any of your groups or other content you entered. The app contains no advertising. The only recipients outside your device are Frankfurter and Cloudflare, which receive your IP address with an exchange-rate request (section 3.4), Sentry, which processes crash reports on our behalf (section 3.5), and Aptabase, which processes usage statistics on our behalf (section 3.6), each only if you allowed it. Reports you share go directly to the app you choose (section 3.3).

### 8. Third-Party Libraries

The app uses open-source libraries for its functions (user interface, the encrypted database, creating and reading PDF files, sharing); none of them transmits data to external servers, except the **Sentry** library for crash reports (section 3.5) and the **Aptabase** library for usage statistics (section 3.6), each only after you allowed it.

### 9. Children's Privacy

The app is not directed at children under 16 (the highest minimum age for digital consent that EU member states set under GDPR Art. 8). We do not knowingly collect data from children.

### 10. Your Rights Under GDPR

- **Right of access** (Art. 15 GDPR) and **to rectification** (Art. 16 GDPR): you can view and edit all data directly in the app.
- **Right to erasure** (Art. 17 GDPR): you can delete members, expenses, payments and whole groups in the app, or uninstall it.
- **Right to data portability** (Art. 20 GDPR): you can share any group as a PDF report that contains its data in a machine-readable form (section 3.3).
- **Right to withdraw consent** (Art. 7(3) GDPR): you can turn off fetching exchange rates, crash reports and usage statistics at any time in **App settings**. Withdrawal does not affect the lawfulness of processing before it.

Since all data is stored only on your device and we have no access to it, you exercise these rights directly in the app.

### 11. Right to Lodge a Complaint

You have the right to lodge a complaint with the competent supervisory authority.

**Austria — Datenschutzbehörde (DSB)**
Barichgasse 40–42, 1030 Wien
[dsb.gv.at](https://www.dsb.gv.at)

**Germany — Bundesbeauftragter für den Datenschutz und die Informationsfreiheit (BfDI)**
[bfdi.bund.de](https://www.bfdi.bund.de)
(or the supervisory authority of the German federal state in which you reside)

**Switzerland — Eidgenössischer Datenschutz- und Öffentlichkeitsbeauftragter (EDÖB)**
[edoeb.admin.ch](https://www.edoeb.admin.ch)
Note: Swiss users are subject to the Swiss Data Protection Act (nDSG / revDSG), not the EU GDPR directly.

### 12. Changes to This Policy

We may update this privacy policy from time to time. The updated version will be published at this URL with a revised "Last updated" date.

### 13. Contact

For any privacy-related questions, please contact us at:
**service@mab-software.at**

---

## Deutsch

**Stand: Januar 2027**

### 1. Verantwortlicher

Diese App wird entwickelt und betrieben von:

**Marcel Ablasser**<br>
Klosterwiesgasse 107a, 8010 Graz<br>
Österreich

E-Mail: service@mab-software.at<br>
Impressum: [mab-software.github.io/imprint](https://mab-software.github.io/imprint)

### 2. Überblick

Evenpot teilt gemeinsame Ausgaben in Gruppen auf, etwa auf einer Reise oder in einer WG, und zeigt, wer wem wie viel schuldet.

**Alles, was Sie eingeben, bleibt verschlüsselt auf Ihrem Gerät und wird nie an uns übertragen.** Es gibt kein Konto, keine Cloud und keine Werbung. Daten verlassen Ihr Gerät nur, wenn Sie selbst den Bericht einer Gruppe teilen (Abschnitt 3.3) und, jeweils nur wenn Sie es erlauben, wenn die App einen Wechselkurs abruft (Abschnitt 3.4), einen Absturzbericht sendet (Abschnitt 3.5) oder Nutzungsstatistiken sendet (Abschnitt 3.6).

### 3. Verarbeitete Daten

#### 3.1 Gruppen und Ausgaben

Die App speichert, was Sie eingeben: Gruppennamen, die Namen der Gruppenmitglieder, Beschreibungen, Beträge, Währungen und Daten der Ausgaben, wer bezahlt hat und wie jede Ausgabe aufgeteilt ist, sowie Zahlungen zwischen Mitgliedern. Gruppenmitglieder sind meist andere Personen; geben Sie bitte nur ein, was diese innerhalb der Gruppe erwarten würden.

Beim ersten Start legt die App drei Beispielgruppen mit erfundenen Namen und Beträgen an, damit Sie sehen, wie sie funktioniert. Sie bleiben wie Ihre eigenen Gruppen auf Ihrem Gerät; Sie können sie löschen oder in den App-Einstellungen wiederherstellen.

#### 3.2 Ihr Name und welches Mitglied Sie sind

Wenn Sie in den App-Einstellungen Ihren Namen eingeben, wird er neuen Gruppen als Mitglied hinzugefügt. Für jede Gruppe merkt sich die App außerdem, welches Mitglied Sie sind und unter welchen Namen Sie dieses Mitglied waren, um Sie in einer Gruppe wiederzuerkennen, die jemand mit Ihnen teilt. Das bleibt auf Ihrem Gerät und ist nie Teil eines geteilten Berichts.

All das wird ausschließlich in einer lokalen Datenbank auf Ihrem Gerät gespeichert, mit SQLCipher verschlüsselt; der Schlüssel wird auf Ihrem Gerät erzeugt und in dessen sicherem Schlüsselspeicher (Android Keystore, iOS-Schlüsselbund) aufbewahrt.

#### 3.3 Teilen des Berichts einer Gruppe (optional)

Wenn Sie auf „Teilen“ tippen, erstellt die App einen PDF-Bericht der Gruppe mit den Namen der Mitglieder, den Beschreibungen, Beträgen und Daten der Ausgaben und übergibt ihn an die App, die Sie im Teilen-Menü Ihres Geräts wählen. Das PDF enthält dieselbe Gruppe außerdem als Daten, damit ein anderes Evenpot sie importieren kann: zusätzlich eine zufällige Kennung der Gruppe (keine Geräte- oder Nutzerkennung), die genaue Aufteilung, die Währungen und die verwendeten Wechselkurse. Wir sind an dieser Übertragung nicht beteiligt und haben keinen Zugriff darauf. Die Datei wird nur für das Teilen im privaten temporären Speicher der App abgelegt und danach gelöscht.

Wenn Sie einen Bericht mit Evenpot öffnen oder an Evenpot teilen, wird die darin enthaltene Gruppe auf Ihrem Gerät gespeichert; eine Gruppe, die Sie bereits haben, wird ersetzt, und ihr bisheriger Stand bleibt als frühere Version erhalten, die Sie wiederherstellen können.

#### 3.4 Wechselkurse (optional, mit Ihrer Erlaubnis)

Für Gruppen mit Ausgaben in mehreren Währungen kann die App diese mit Tageskursen von **Frankfurter** (frankfurter.dev) umrechnen, einem kostenlosen Open-Source-Dienst, der die Kurse der Europäischen Zentralbank und anderer Zentralbanken veröffentlicht. Die App fragt Sie einmal vor der ersten Anfrage; Ihre Antwort können Sie jederzeit unter **App-Einstellungen → Wechselkurse abrufen** ändern. Bis Sie es erlauben, ist der Abruf aus.

Jede Anfrage enthält nur die beiden Währungscodes und das Datum. Namen, Beträge oder andere Inhalte Ihrer Gruppen werden nicht gesendet. Abgerufene Kurse werden mit der Gruppe auf Ihrem Gerät gespeichert.

Wie jeder Server im Internet erhält Frankfurter mit der Anfrage die IP-Adresse Ihres Geräts. Frankfurter wird von **Line of Flight B.V.** (company@lineofflig.ht) betrieben. Nach Angaben des Betreibers steht der Server in der EU und speichert keine Zugriffsprotokolle; nur eine fehlerhafte Anfrage kann eine IP-Adresse in einem kleinen, laufend überschriebenen Fehlerprotokoll hinterlassen. Vor dem Server sitzt **Cloudflare, Inc.** (USA) zum Zwischenspeichern und zum Schutz vor Angriffen und verarbeitet dafür die IP-Adresse, möglicherweise außerhalb der EU. Cloudflare gibt an, unter dem EU-U.S. Data Privacy Framework zertifiziert zu sein, für das die Europäische Kommission einen Angemessenheitsbeschluss erlassen hat, und stützt sich ansonsten auf die EU-Standardvertragsklauseln.

#### 3.5 Absturzberichte (optional, mit Ihrer Erlaubnis)

Um Fehler zu finden und zu beheben, kann die App Absturzberichte mit **Sentry** (Functional Software, Inc., USA) senden. Das ist **aus, bis Sie es erlauben**: Die App fragt Sie einmal, zusammen mit den Nutzungsstatistiken, und Sie können Ihre Antwort jederzeit unter **App-Einstellungen → Datenschutz** ändern. Bis Sie es erlauben, wird die Bibliothek für Absturzberichte nicht einmal gestartet, und es wird nichts erfasst.

Wenn Sie es erlauben:
- Ein Bericht enthält nur technische Angaben: die Art des Fehlers und wo im Code der App er auftrat (Stacktrace), die App-Version, das Gerätemodell, die Version des Betriebssystems und den Zustand der App (zum Beispiel, ob sie im Vordergrund war). **Gruppen, Namen von Mitgliedern, Beträge oder andere Inhalte, die Sie eingegeben haben, sind nicht enthalten**: Die Fehlertexte und Meldungen, die solche Inhalte zitieren könnten, der Benutzer und Protokolleinträge werden vor dem Senden auf Ihrem Gerät entfernt, und es werden keine Bildschirmfotos aufgenommen.
- Ein Bericht wird nur gesendet, wenn ein Fehler auftritt; es gibt keine Nutzungs- oder Sitzungsdaten. Ein Bericht, der nicht sofort gesendet werden kann, etwa ohne Internetverbindung, wartet im privaten Cache der App, bis er gesendet wird; das Ausschalten der Absturzberichte löscht ihn.
- Wie jeder Server im Internet erhält Sentry mit einem Bericht die IP-Adresse Ihres Geräts; die App sendet sie nicht als Benutzerdaten, und Sentry ist so eingestellt, dass IP-Adressen nicht gespeichert werden. Aus der IP-Adresse leitet Sentry einen ungefähren Standort (Stadt und Land) ab, der mit dem Bericht gespeichert wird.
- Berichte werden auf Servern von Sentry in der EU (`de.sentry.io`) in unserem Auftrag auf Grundlage eines Auftragsverarbeitungsvertrags (Art. 28 DSGVO) gespeichert und verarbeitet. Sollte Sentry von außerhalb der EU darauf zugreifen, etwa für Support oder Sicherheit, ist das durch das EU-U.S. Data Privacy Framework und die EU-Standardvertragsklauseln im Auftragsverarbeitungsvertrag von Sentry abgesichert (Art. 45 und 46 DSGVO).

#### 3.6 Nutzungsstatistiken (optional, mit Ihrer Erlaubnis)

Um zu sehen, welche Funktionen genutzt werden, kann die App Nutzungsstatistiken mit **Aptabase** senden. Das ist **aus, bis Sie es erlauben**: Die App fragt Sie einmal, zusammen mit den Absturzberichten, und Sie können Ihre Antwort jederzeit unter **App-Einstellungen → Datenschutz** ändern. Bis Sie es erlauben, wird die Bibliothek für Statistiken nicht gestartet.

Wenn Sie es erlauben:
- Die App sendet diese Ereignisse, jeweils ohne weitere Angaben, sofern nicht anders angegeben:
  - die App wurde gestartet (`app_started`) und, als zweites Ereignis, eine grobe Anzahl Ihrer Gruppen ohne die Beispiele (`groups_loaded`): 0, 1–5, 6–20 oder mehr als 20;
  - eine Gruppe wurde angelegt (`group_created`), eine Ausgabe hinzugefügt (`expense_added`) oder eine Zahlung zwischen Mitgliedern erfasst (`repayment_added`);
  - das Teilen-Menü wurde mit dem Bericht einer Gruppe geöffnet (`report_shared`) oder ein Bericht importiert (`report_imported`);
  - das Abrufen von Wechselkursen wurde auf die Frage der App erlaubt (`rates_allowed`) oder abgelehnt (`rates_declined`);
  - eine frühere Version einer Gruppe wurde wiederhergestellt (`version_restored`).

  **Gruppennamen, Namen von Mitgliedern, Beträge, Beschreibungen oder andere Inhalte, die Sie eingegeben haben, sind nie enthalten.**
- Mit jedem Ereignis erhält Aptabase die Uhrzeit, die App-Version und Build-Nummer, das Betriebssystem und dessen Version, die Sprach- und Regionseinstellung (zum Beispiel `de_AT`), ob es sich um eine Debug-Version handelt und die Version der Aptabase-Bibliothek, sowie eine zufällige Sitzungskennung, die nach einer Stunde ohne Nutzung wechselt. Es gibt keine dauerhafte Geräte- oder Nutzerkennung, Ereignisse können daher nicht tagesübergreifend Ihnen oder Ihrem Gerät zugeordnet werden.
- Wie jeder Server im Internet erhält Aptabase die IP-Adresse Ihres Geräts und den User-Agent der Anfrage. Nach Angabe von Aptabase werden sie nur im Arbeitsspeicher verwendet und nicht gespeichert: Daraus werden Ihr Land und Ihre Region abgeleitet (kein genauerer Standort), die mit den Ereignissen gespeichert werden, sowie eine pseudonyme Tageskennung, ein Hash mit einem Schlüssel, der alle 24 Stunden wechselt und spätestens nach 48 Stunden gelöscht wird, sodass Ereignisse verschiedener Tage nicht verbunden werden können.
- Aptabase verarbeitet die Daten auf Servern in der EU in unserem Auftrag auf Grundlage eines Auftragsverarbeitungsvertrags (Art. 28 DSGVO).
- Noch nicht gesendete Ereignisse werden nur im Arbeitsspeicher der App gehalten; das Ausschalten der Statistiken verwirft sie. Nur ein Paket, das in diesem Moment bereits unterwegs ist, kann noch ankommen.

#### 3.7 App-Einstellungen

Ihre Einstellungen, etwa ob Wechselkurse abgerufen oder Absturzberichte und Nutzungsstatistiken gesendet werden dürfen, werden in derselben verschlüsselten Datenbank auf Ihrem Gerät gespeichert.

### 4. Berechtigungen

| Berechtigung | Zweck |
|-------------|-------|
| Internet (INTERNET) | Nur zum Abrufen von Wechselkursen (Abschnitt 3.4), Senden von Absturzberichten (Abschnitt 3.5) und Senden von Nutzungsstatistiken (Abschnitt 3.6), jeweils wenn Sie es erlaubt haben |

Die App fordert keine weiteren Berechtigungen an. Einen Bericht, den Sie mit ihr öffnen oder an sie teilen, liest sie ohne Zugriff auf Ihre übrigen Dateien.

### 5. Rechtsgrundlage (DSGVO)

- **Art. 6 Abs. 1 lit. b DSGVO – Vertragserfüllung:** Das Speichern und Berechnen Ihrer Gruppen ist die Funktion der App, die Sie nutzen möchten.
- **Art. 6 Abs. 1 lit. a DSGVO – Einwilligung:** Wechselkurse werden abgerufen (Abschnitt 3.4), Absturzberichte gesendet (Abschnitt 3.5) und Nutzungsstatistiken gesendet (Abschnitt 3.6), jeweils erst nachdem Sie es erlaubt haben; Sie können jedes davon jederzeit in den App-Einstellungen widerrufen.

Die Daten, die Sie über andere Personen eingeben, verarbeiten Sie selbst für Ihre privaten Zwecke.

### 6. Speicherdauer

Ihre Daten bleiben auf Ihrem Gerät, bis Sie sie in der App löschen (eine Gruppe mit all ihren Daten, früheren Versionen und Wechselkursen) oder die App deinstallieren. Wir haben keinen Zugriff darauf und können sie nicht in Ihrem Namen löschen. Frankfurter und Cloudflare speichern IP-Adressen nach ihren eigenen Regeln (Abschnitt 3.4). Sentry löscht Absturzberichte automatisch nach spätestens 90 Tagen (Abschnitt 3.5). Aptabase speichert Nutzungsstatistiken bis zu 5 Jahre; da sie Ihnen nicht zugeordnet werden können, ist eine Löschung auf Anfrage nicht möglich (Abschnitt 3.6).

### 7. Datenweitergabe

Wir erhalten keine Ihrer Gruppen oder anderen Inhalte, die Sie eingegeben haben. Die App enthält keine Werbung. Die einzigen Empfänger außerhalb Ihres Geräts sind Frankfurter und Cloudflare, die mit einer Wechselkurs-Anfrage Ihre IP-Adresse erhalten (Abschnitt 3.4), Sentry, das in unserem Auftrag Absturzberichte verarbeitet (Abschnitt 3.5), und Aptabase, das in unserem Auftrag Nutzungsstatistiken verarbeitet (Abschnitt 3.6), jeweils nur wenn Sie es erlaubt haben. Berichte, die Sie teilen, gehen direkt an die App, die Sie wählen (Abschnitt 3.3).

### 8. Drittanbieter-Bibliotheken

Die App verwendet Open-Source-Bibliotheken für ihre Funktionen (Benutzeroberfläche, die verschlüsselte Datenbank, Erstellen und Lesen von PDF-Dateien, Teilen); keine davon überträgt Daten an externe Server, außer der **Sentry**-Bibliothek für Absturzberichte (Abschnitt 3.5) und der **Aptabase**-Bibliothek für Nutzungsstatistiken (Abschnitt 3.6), jeweils nur nachdem Sie es erlaubt haben.

### 9. Datenschutz von Kindern

Die App richtet sich nicht an Kinder unter 16 Jahren (das höchste Mindestalter für die digitale Einwilligung, das EU-Mitgliedstaaten gemäß Art. 8 DSGVO festlegen). Wir erheben wissentlich keine Daten von Kindern.

### 10. Ihre Rechte gemäß DSGVO

- **Auskunft** (Art. 15 DSGVO) und **Berichtigung** (Art. 16 DSGVO): Sie können alle Daten direkt in der App ansehen und bearbeiten.
- **Löschung** (Art. 17 DSGVO): Sie können Mitglieder, Ausgaben, Zahlungen und ganze Gruppen in der App löschen oder die App deinstallieren.
- **Datenübertragbarkeit** (Art. 20 DSGVO): Sie können jede Gruppe als PDF-Bericht teilen, der ihre Daten in maschinenlesbarer Form enthält (Abschnitt 3.3).
- **Widerruf der Einwilligung** (Art. 7 Abs. 3 DSGVO): Sie können den Abruf von Wechselkursen, die Absturzberichte und die Nutzungsstatistiken jederzeit in den **App-Einstellungen** ausschalten. Der Widerruf berührt nicht die Rechtmäßigkeit der Verarbeitung bis dahin.

Da alle Daten nur auf Ihrem Gerät gespeichert sind und wir keinen Zugriff darauf haben, üben Sie diese Rechte direkt in der App aus.

### 11. Beschwerderecht

Sie haben das Recht, Beschwerde bei der zuständigen Aufsichtsbehörde einzulegen.

**Österreich – Datenschutzbehörde (DSB)**
Barichgasse 40–42, 1030 Wien
[dsb.gv.at](https://www.dsb.gv.at)

**Deutschland – Bundesbeauftragter für den Datenschutz und die Informationsfreiheit (BfDI)**
[bfdi.bund.de](https://www.bfdi.bund.de)
(oder die Aufsichtsbehörde des Bundeslandes, in dem Sie wohnen)

**Schweiz – Eidgenössischer Datenschutz- und Öffentlichkeitsbeauftragter (EDÖB)**
[edoeb.admin.ch](https://www.edoeb.admin.ch)
Hinweis: Für Nutzerinnen und Nutzer in der Schweiz gilt das Schweizer Datenschutzgesetz (nDSG / revDSG), nicht unmittelbar die DSGVO.

### 12. Änderungen dieser Datenschutzerklärung

Wir können diese Datenschutzerklärung von Zeit zu Zeit aktualisieren. Die aktualisierte Fassung wird unter dieser URL mit neuem Stand veröffentlicht.

### 13. Kontakt

Bei Fragen zum Datenschutz erreichen Sie uns unter:
**service@mab-software.at**
