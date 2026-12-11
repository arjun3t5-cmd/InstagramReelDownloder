# Reel Downloader — Android MVP

यह शुरुआती Android प्रोजेक्ट Kotlin में बनाया गया है।

## अभी क्या काम करता है
- Dark theme वाला Android UI
- Clipboard से लिंक paste करना
- दूसरे ऐप से share किए गए text link को लेना
- अनुमति प्राप्त direct HTTPS `.mp4` URL को Android Download Manager से Downloads folder में सेव करना
- Instagram ऐप खोलना
- Instagram URL को पहचानकर direct extraction से रोकना

## जरूरी सीमा
Instagram Reel URL से वीडियो निकालना, private content access करना, login/session cookies पढ़ना,
या Instagram की सुरक्षा/तकनीकी सीमाएँ bypass करना इस MVP में शामिल नहीं है।
अपने Reel के लिए Instagram में उपलब्ध आधिकारिक download विकल्प का उपयोग करें।
केवल अपने या डाउनलोड की अनुमति प्राप्त वीडियो ही सेव करें।

## Build
1. इस ZIP को Android Studio वाले कंप्यूटर पर खोलें।
2. Gradle sync पूरा होने दें।
3. `app` configuration चुनकर Run करें।
4. Play Store के लिए Android App Bundle (AAB) बनाएं: Build > Generate Signed Bundle / APK > Android App Bundle.

## Phone-only स्थिति
सिर्फ Android फोन पर इस प्रोजेक्ट को compile करना संभव हो सकता है, लेकिन Android Studio का आधिकारिक workflow कंप्यूटर के लिए है।
फोन पर compatible Android IDE या cloud build service की जरूरत पड़ेगी।
इस ZIP में Gradle wrapper शामिल नहीं है; Android Studio इसे अपने Gradle installation से build कर सकता है।

## Play Store से पहले जरूरी काम
- App icon, screenshots, privacy policy और support email जोड़ें।
- वास्तविक device testing और crash testing करें।
- Data Safety form सही-सही भरें।
- Google Play की current target API, account verification और testing requirements जांचें।
- App का नाम/description ऐसा न रखें जो Instagram द्वारा endorsed होने का भ्रम पैदा करे।
- Google Play approval की गारंटी नहीं है।
