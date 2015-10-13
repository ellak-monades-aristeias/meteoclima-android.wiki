Η εφαρμογή που αναπτύχθηκε είναι Native Android γραμμένη σε Java. Είναι συμβατή με όλες τις εκδόσεις του Android ξεκινώντας από την έκδοση 2.2 (API level 8) μέχρι και την πιο πρόσφατη έκδοση 5.1 (API level 22) καλύπτοντας έτσι το 99% των ενεργών συσκευών δεδομένου ότι οι ενεργές συσκευές που τρέχουν έκδοση αρχαιότερη του Android 2.2 αποτελούν μόλις το 1% του συνόλου των ενεργών συσκευών. 
Η υλοποίηση της εφαρμογής πραγματοποιήθηκε στο Android Studio IDE που είναι το επίσημα υποστηριζόμενο IDE από την Google. 
Το εκτελέσιμο apk της εφαρμογής είναι διαθέσιμο στον παρακάτω σύνδεσμο: https://dl.dropboxusercontent.com/u/13310001/meteoclima-android.apk

## Βιβλιοθήκες
* Η εφαρμογή χρησιμοποιεί τα Google Play Services για τον εντοπισμό της θέσης του χρήστη. Για να διατηρήσει την συμβατότητα της με την έκδοση 2.2 του Android χρησιμοποιήθηκε η έκδοση `com.google.android.gms:play-services:3.2.65` (Google Play Services for Froyo).
* Επίσης για την χρήση στοιχείων του UI νεώτερων της έκδοσης 2.2 του Android και ταυτόχρονη διατήρηση της συμβατότητας με την έκδοση αυτή χρησιμοποιήθηκε η support library `com.android.support:support-v4:22.0.0`.
* Τέλος για την απεικόνιση διαγραμμάτων χρησιμοποιήθηκε η ελεύθερη βιβλιοθήκη ανοιχτού κώδικα AchartEngine (http://www.achartengine.org/)

## Γραφικά
Τα εικονίδια που χρησιμοποιήθηκαν για την απεικόνιση των καιρικών συνθηκών διατίθενται με άδεια <a href="http://creativecommons.org/licenses/by-sa/3.0/">Creative Commons Attribution-Share Alike 3.0</a> στην διεύθυνση http://www.enthropia.com/labs/graphics/bubble.php.

## Άδεια χρήσης
<a href="https://github.com/ellak-monades-aristeias/meteoclima-android/blob/master/LICENSE_GR.pdf">EUPL v1.1</a>