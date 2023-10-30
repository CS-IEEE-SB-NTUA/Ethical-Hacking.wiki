# ΕΙΣΑΓΩΓΗ

Το [Kali Linux](https://www.kali.org/) είναι ένα [Linux Distribution](https://en.wikipedia.org/wiki/Linux_distribution) που προτιμάται από Hackers και Penetration Testers καθώς έχει προεγκατεστημένα πολλά χρήσιμα εργαλεία. Επειδή είναι ένα πολύ ειδικού σκοπού distro δεν προτείνουμε την  εγκατάσταση του ως κύριο λειτουργικό σύστημα ειδικά σε όσους δεν έχουν εξοικείωση με το Linux γενικότερα. Αντί αυτού προτείνουμε 4 λύσεις:


- [Εγκατάσταση σε Virtual Machine με pre-bult vm](https://github.com/CS-IEEE-SB-NTUA/Ethical-Hacking/wiki/Kali-Linux-Installation/_edit#%CE%B5%CE%B3%CE%BA%CE%B1%CF%84%CE%B1%CF%83%CF%84%CE%B1%CF%83%CE%B7-%CF%83%CE%B5-virtual-machine-%CE%BC%CE%B5-pre-built-vm) [beginner friendly].
- [Εγκατάσταση σε Virtual Machine μεσω iso](https://github.com/CS-IEEE-SB-NTUA/Ethical-Hacking/wiki/Kali-Linux-Installation/_edit#%CE%B5%CE%B3%CE%BA%CE%B1%CF%84%CE%B1%CF%83%CF%84%CE%B1%CF%83%CE%B7-%CF%83%CE%B5-virtual-machine-%CE%BC%CE%B5%CF%83%CF%89-iso) [intermidiate].
- [Εγκατάσταση ως live usb](https://github.com/CS-IEEE-SB-NTUA/Ethical-Hacking/wiki/Kali-Linux-Installation/_edit#%CE%B5%CE%B3%CE%BA%CE%B1%CF%84%CE%B1%CF%83%CF%84%CE%B1%CF%83%CE%B7-%CF%89%CF%83-live-usb---dual-boot) [intermidiate]
- [Εγκατάσταση παράλληλα με άλλο λειτουργικό (Dual Boot)](https://github.com/CS-IEEE-SB-NTUA/Ethical-Hacking/wiki/Kali-Linux-Installation/_edit#%CE%B5%CE%B3%CE%BA%CE%B1%CF%84%CE%B1%CF%83%CF%84%CE%B1%CF%83%CE%B7-%CF%89%CF%83-live-usb---dual-boot) [advanced].

Επειδή η 4η επιλογή ακολουθεί σε μεγάλο βαθμό τα βήματα της 3ης θα τις καλύψουμε μαζί.  Γενικά το dual boot δεν προτείνεται σε όσους δεν έχουν εγκαταστήσει ξανά λειτουργικό, μιας και υπάρχει πιθανότητα να σβήσει όλα τα δεδομένα στο δίσκο.


# ΕΓΚΑΤΑΣΤΑΣΗ ΣΕ VIRTUAL MACHINE με pre-built vm
- Κατεβάζουμε και εγκαθιστούμε Virtual Machine Hypervisor (πχ [VirtualBox](https://www.virtualbox.org/), [VMWare](https://www.vmware.com/))
- [Κατεβάζουμε το κατάλληλο pre-built VM](https://www.kali.org/get-kali/#kali-virtual-machines), με βαση τον Hypervisor μας (απλό όχι [weekly](https://github.com/CS-IEEE-SB-NTUA/Ethical-Hacking/wiki/Kali-Linux-Installation/_edit#%CF%80%CE%BF%CE%B9%CE%BF-%CE%B5%CE%AF%CE%BD%CE%B1%CE%B9-%CF%84%CE%BF-%CE%BA%CE%B1%CF%84%CE%AC%CE%BB%CE%BB%CE%B7%CE%BB%CE%BF-iso) ).
- Κάνουμε extract το 7z αρχείο που κατεβάσαμε *(για Linux `7z x kali-linux[year].[version]-virtualbox-amd64.7z`).*

### Για VirtualBox
- Πατάμε Add
- Επιλέγουμε το αρχείο `kali-linux[year].[version]-virtualbox-amd64.vbox` που κάναμε extract.
-  Πατάμε Start και συνδεόμαστε με :
	- username `kali`
	- password `kali`

# ΕΓΚΑΤΑΣΤΑΣΗ ΣΕ VIRTUAL MACHINE μεσω ISO
- Κατεβάζουμε και εγκαθιστούμε Virtual Machine Hypervisor (πχ [VirtualBox](https://www.virtualbox.org/), [VMWare](https://www.vmware.com/))
- [Κατεβάζουμε το κατάλληλο ISO] (βλ. [Ερωτήσεις](https://github.com/CS-IEEE-SB-NTUA/Ethical-Hacking/wiki/Kali-Linux-Installation/_edit#%CE%B5%CF%81%CF%89%CF%84%CE%B7%CF%83%CE%B5%CE%B9%CF%83))

### Για VirtualBox

- Επιλέγουμε New
- Δίνουμε όνομα, path και επιλέγουμε Type:Linux Version:Linux(64bit)
- Memory – τουλ. 1GB (1024MB)
- Disk - Create Virtual hard disk – τουλ. 8GB
- Create
- Από τις ρυθμίσεις επιλέγουμε :
    - System: Boot Order: Να είναι πρώτο το Optical, Processor -2CPUs
    - Storage: Controler:IDE – Optical Drive, Επιλέγουμε το ISO που κατέβασαμε.
   -  Ό,τι άλλη ρύθμιση θέλουμε (Bidirectional clipboard κλπ.)
- Όταν τελειώσου με τις ρυθμίσεις πατάμε Start
- Επιλέγουμε Graphical Install
- Ακολουθούμε τα βήματα του Installer. Αφήνουμε default domain name και στο δίσκο επιλέγουμε Guided- use entire disk.


# ΕΓΚΑΤΑΣΤΑΣΗ ΩΣ LIVE USB - DUAL BOOT
- [Κατεβάζουμε το κατάλληλο ISO](https://www.kali.org/get-kali/) (βλ. [Ερωτήσεις](https://github.com/CS-IEEE-SB-NTUA/Ethical-Hacking/wiki/Kali-Linux-Installation/_edit#%CE%B5%CF%81%CF%89%CF%84%CE%B7%CF%83%CE%B5%CE%B9%CF%83))
- [Κατεβάζουμε και τρέχουμε το Rufus](https://rufus.ie/el/)
- Επιλέγουμε το USB
- Επιλέγουμε το ISO από το Menu SELECT
- Επιλέγουμε το μέγεθος του Persistent Partition (μόνο για Live Boot με Persistence)
- Στα υπόλοιπα μενού αφήνουμε τις προεπιλογές (εκτός αν υπάρχει λόγος)
- Πατάμε START
- Κάνουμε restart τον υπολογιστή και από το BIOS επιλέγουμε να bootαρει από το USB
- Επιλέγουμε την κατάλληλη επιλογή (Live system/Live system with persistence)

 - Για dual boot επιλέγω Graphical Install και **προσέχω πολύ να μη σβήσω το κύριο λειτουργικό.**

# ΕΡΩΤΗΣΕΙΣ

#### **Ποια μέθοδο να επιλέξω;**

Κάθε μέθοδος έχει τα θετικά και τα αρνητικά της. Τo VM, ενώ είναι πολύ πιο απλό στην εγκατάσταση και δίνει τη δυνατότητα να δουλεύουμε παράλληλα με το κύριο λειτουργικό μας, δεν εκμεταλλεύεται πλήρως τη συσκευή, καθώς μπορεί να έχει στην διάθεση του μόνο υποσύνολο των διαθέσιμων πυρήνων και μνήμης. Ειδικά σε παλιότερα συστήματα η χρήση του είναι δύσκολη.Επίσης δεν προτείνεται περιπτώσεις όπου χρειάζεται άμεση επικοινωνία με το hardware (πχ wifi-hacking ).
Αντίθετα η χρήση Live USB ή Dual Boot δίνει πλήρη πρόσβαση στους πόρους και το hardware του υπολογιστή όμως είναι λίγο πιο δύσκολη στην εγκατάσταση. Επίσης η χρήση Live USB έχει ένα επιπλέον θετικό, ότι μπορεί κανείς να έχει το μηχάνημα του πάντα μαζί του και να το τρέξει σε οποιονδήποτε συμβατό υπολογιστή (😮 ). Όμως χρειάζεται σχετικά μεγάλο USB (τουλ. 32GB).

####  **Ποιο είναι το κατάλληλο ISO;**

Αρχικά επιλέγω το κατάλληλο ανάλογα με την αρχιτεκτονική του υπολογιστή μου (32 – 64 bit). Πέραν αυτού εξαρτάται από την μέθοδο εγκατάστασης. Για VM και Dual Boot προτείνεται το Bare Metal που στην ουσία είναι η default έκδοση του Kali. 

Δίνει διάφορες επιλογές που είναι:
- Installer: Ο default Installer
- NetInstaller: Το πιο μικρό ISO, κατεβάζει όλα τ πακέτα κατά την εγκατάσταση
- Everything* :  Ένα τεράστιο ISO που έχει μέσα τα πάντα

- Weekly* : Περιέχει τις τελευταίες (untested) εκδόσεις

 \**τα πακέτα αυτά είναι πολύ situational και δεν προτείνονται*
 
Για το Live USB επιλέγω το [Live Boot](https://www.kali.org/get-kali/#kali-live). Επιλέγω τον απλό Installer. Για τις άλλες επιλογές βλ. παραπάνω.

#### **Είναι απαραίτητο το Rufus για τη δημιουργία Bootable USB;**

Όχι. Υπάρχουν και άλλα προγράμματα που κάνουν την ίδια δουλειά ([Balena Etcher](https://etcher.balena.io/), [mkusb](https://help.ubuntu.com/community/mkusb)) όμως προσωπικά το Rufus είναι το μόνο που κάνει τόσο εύκολη τη δημιουργία persistent partition πολύ απλή για το Kali. Από προσωπική εμπειρία τα υπόλοιπα προγράμματα που δοκιμάσαμε θέλουν λίγο
παραπάνω ψάξιμο και κόπο.

####  **Ποιο VM Hypervisor να επιλέξω;**

Είναι καθαρά θέμα προτίμησης. Προσωπικά έχουμε δοκιμάσει το Virtual Box και το VMWare και δεν
έχουν παρουσιάσει προβλήματα.

#### **Στο pre-built vm και στην live εγκατάσταση μου ζητάει κωδικό χρήστη αλλά εγώ δεν όρισα ποτέ. Ποιος είναι;**

`kali` 

#### **Αν δεν δουλέψει η εγκατάσταση τι κάνω;**

Τα περισσότερα προβλήματα που μπορεί να συμβούν λύνονται με απλή αναζήτηση στο internet. Όμως αν υπάρχει κάτι που δεν βρίσκεις η δυσκολεύεσαι να καταλάβεις μη διστάσεις να στείλεις στις ομαδικές του discord, του  messenger καθώς και στα προσωπικά προφίλ των coordinators. Θα χαρούμε να βοηθήσουμε!
## KALI ΑΡΧΗ!!!