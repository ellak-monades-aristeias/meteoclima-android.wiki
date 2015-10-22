**Παραδοτέο 1:** Οι κατάλληλα διαμορφωμένες βάσεις δεδομένων των ατμοσφαιρικών συνθηκών που επικρατούν στην Ευρώπη και την Ελλάδα.

Τα προγνωστικά δεδομένα του μοντέλου πρόγνωσης της ACDG για την Ευρώπη και την Ελλάδα εξάγονται για όλα τα πλεγματικά σημεία ανά 3 ώρες και γράφονται καθημερινά σε ένα αρχείο CSV.

Για την βέλτιστη παρουσίαση και χρήση των προγνωστικών δεδομένων ανέπτυξα ένα web service το οποίο παίρνει ως παραμέτρους ένα γεωγραφικό στίγμα (latitude και longitude) και επιστρέφει 24 προβλέψεις σε μορφή JSON. Οι προβλέψεις αφορούν τις τωρινές καιρικές συνθήκες για το πλησιέστερο πλεγματικό σημείο στο γεωγραφικό στίγμα που δόθηκε και για τις επόμενες ώρες και ημέρες. Η απόσταση του πλεγματικού σημείου από το γεωγραφικό στίγμα που δόθηκε δίνεται στην απάντηση του web service στην μεταβλητή distance.

Ο κώδικας του web service βρίσκεται στο repository στον φάκελο server-side ([https://github.com/ellak-monades-aristeias/meteoclima-android/tree/master/server-side](https://github.com/ellak-monades-aristeias/meteoclima-android/tree/master/server-side)).

Η MySQL βάση δεδομένων την οποία διαβάζει το web service ενημερώνεται αυτόματα καθημερινά από το παραγόμενο CSV αρχείο με την βοήθεια του παρακάτω SQL query:

	LOAD DATA LOCAL INFILE '/home/spyros/meteoclima.csv' 
	INTO TABLE meteoclima
	FIELDS TERMINATED BY ';' 
	LINES TERMINATED BY '\n'
	(yy,mm,dd,hh,lat,lon,mslp,temp,rain,snow,windsp,winddir,relhum,lcloud,mcloud,hcloud,weatherImage,windBeaufort,landOrSea,heatIndex,windDirSym);

Ο μοναδικός πίνακας της βάσης έχει δημιουργηθεί με το παρακάτω SQL query:

	CREATE TABLE meteoclima (
		id INT NOT NULL AUTO_INCREMENT,
		yy YEAR(4) NOT NULL,
		mm TINYINT NOT NULL,
		dd TINYINT NOT NULL,
		hh TINYINT NOT NULL,
		lat DECIMAL(10, 8) NOT NULL,
		lon DECIMAL(11, 8) NOT NULL,
		mslp VARCHAR(10) NOT NULL,
		temp VARCHAR(10) NOT NULL,
		rain VARCHAR(10) NOT NULL,
		snow VARCHAR(10) NOT NULL,
		windsp VARCHAR(10) NOT NULL,
		winddir VARCHAR(10) NOT NULL,
		relhum VARCHAR(10) NOT NULL,
		lcloud VARCHAR(10) NOT NULL,
		mcloud VARCHAR(10) NOT NULL,
		hcloud VARCHAR(10) NOT NULL,
		weatherImage INT NOT NULL,
		windBeaufort INT NOT NULL,
		landOrSea INT NOT NULL,
		heatIndex VARCHAR(10) NOT NULL,
		windDirSym VARCHAR(10) NOT NULL,
		PRIMARY KEY (id),
		INDEX (lat,lon)
	);

Το αρχείο CSV παράγεται καθημερινά.
Μπορείτε να κατεβάσετε το αρχείο CSV που παράχθηκε στις 22/9/2015 εδώ: [http://195.251.31.119/~android/meteoclima20150922.csv](http://195.251.31.119/~android/meteoclima20150922.csv)

Το web service είναι διαθέσιμο στο URL [http://195.251.31.119/~android/db_get_locations.php](http://195.251.31.119/~android/db_get_locations.php) και παίρνει ως παραμέτρους το lat και το lon πχ: [http://195.251.31.119/~android/db_get_locations.php?lat=38.66900000&lon=12.20800000](http://195.251.31.119/~android/db_get_locations.php?lat=38.66900000&lon=12.20800000)

Οι στήλες του αρχείο CSV είναι ίδιες με τις στήλες τις βάσης MySQL και φυσικά με τις μεταβλητές που επιστρέφει το web service σε μορφή JSON.

Οι επεξηγήσεις τους είναι οι εξής:

	Έτος (yy)
	Μήνας (mm)
	Ημέρα(dd)
	Ώρα (hh)
	Γεωγ. πλάτος (lat)
	Γεωγ. μήκος (lon)
	Πίεση (mslp)
	Θερμοκρασία (temp)
	Βροχόπτωση 3-ώρου (rain)
	Χιονόπτωση 3-ώρου (snow)
	Ένταση ανέμου σε m/s (windsp)
	Διεύθυνση ανέμου (winddir)
	Σχετική υγρασία (relhum)
	Χαμηλή νέφωση (lcloud)
	Μεσαία νέφωση (mcloud)
	Υψηλή νέφωση (hcloud)
	Κωδικός πρόβλεψης βλ. παρακάτω (weatherImage)
	Ένταση ανέμου σε Beaufort (windBeaufort)
	Ξηρά-0 ή Θάλασσα-1 (landOrSea)
	Αίσθηση της ζέστης (heatIndex)
	Διεύθυνση ανέμου με σύμβολο πχ το NW είναι βορειοδυτικός άνεμος (windDirSym)

Ο κωδικός πρόβλεψης weatherImage αντιστοιχεί στις παρακάτω καιρικές συνθήκες και εξυπηρετεί την εμφάνιση της σωστής εικόνας για την απεικόνιση των καιρικών συνθηκών από την εφαρμογή android.

	1: ηλιοφάνεια
	2: ηλιοφάνεια και αραιές νεφώσεις
	3: ηλιοφάνεια και πυκνές νεφώσεις
	4: νεφώσεις
	5: ηλιοφάνεια νεφώσεις βροχή
	6: νεφώσεις βροχή
	7: ηλιοφάνεια νεφώσεις καταιγίδα
	8: νεφώσεις καταιγίδα
	9: ηλιοφάνεια νεφώσεις χιόνι
	10: νεφώσεις χιόνι
	11: ηλιοφάνεια νεφώσεις πολύ χιόνι
	12: νεφώσεις πολύ χιόνι

*Λόγω διακοπών στη παροχή της υπηρεσίας από την ομάδα ACDG η εφαρμογή προσαρμόστηκε ούτως ώστε να χρησιμοποιεί δεδομένα από το http://openweathermap.org/.

Η κώδικας της αρχικής εφαρμογής είναι διαθέσιμος εδώ: https://github.com/ellak-monades-aristeias/meteoclima-android/tree/73eb2b70324187f065809d509d92a1e4beaffc08 (το depository την ημερομηνία 5 Οκτωβρίου 2015)

Για λόγους τεκμηρίωσης της εργασίας που εκπονήθηκε μπορείτε να κατεβάσετε το αρχείο CSV που παράχθηκε τη 1/9/2015 εδώ: [http://83.212.85.153/~spyros/meteoclima.csv](http://83.212.85.153/~spyros/meteoclima.csv)

Το web service είναι διαθέσιμο (με σταθερή ημερομηνία 1/9/2015) στο URL [http://83.212.85.153/~spyros/meteoclima/db_get_locations.php](http://83.212.85.153/~spyros/meteoclima/db_get_locations.php) και παίρνει ως παραμέτρους το lat και το lon πχ: [http://83.212.85.153/~spyros/meteoclima/db_get_locations.php?lat=38.66900000&lon=12.20800000](http://83.212.85.153/~spyros/meteoclima/db_get_locations.php?lat=38.66900000&lon=12.20800000) 

Τα δεδομένα της ομάδας ACDG παρέχονται δωρεάν σε human readable μορφή στην διεύθυνση http://meteoclima.hua.gr/.