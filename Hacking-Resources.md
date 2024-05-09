Βλέπε και [CTF101](https://ctf101.org/).

## General Resources

Παρακάτω αναφέρονται κάποια sites που hostάρουν ctf challenges όλων των κατηγοριών. Πολλά έχουν tutorials είτε πηγαίνουν easy 2 hard, οπότε αξίζει φουλ να τα τσεκάρετε για να μάθετε stuff:

*    [Tryhackme](https://tryhackme.com/)
*    [HackTheBox](https://www.hackthebox.com/)
*    [Root-Me](https://www.root-me.org/?lang=en)
*    [PicoCTF](https://play.picoctf.org/)
*    [VulnHub](https://www.vulnhub.com/)
*    [samclass](https://samsclass.info/)
*    [Pwn College](https://pwn.college/)

Και επίσης υπάρχουν τα wargames που ουσιαστικά πρόκειται για machines με πίστες που ο σκοπός είναι να τις περάσεις όλες:

*    [OverTheWire](https://overthewire.org/wargames/)


## Web

Αφορά τον εντοπισμό τρωτών σημείων σε servers και την εκμετάλλευση αυτών για απόκτηση πρόσβασης σε λογαριασμούς χρηστών, εύρεση τοπικών αρχείων του μηχανήματος που τρέχει τον σερβερ, εκτέλεση κώδικα, απόκτηση reverse shell κ.α.

Κύριες τεχνικές:
*    SQL Injection
*    LFI (Local File Inclusion)
*    RCE (Remote Code Execution)
*    Server Side / Cross Site Request Forgery
*    Cross Site Scripting
*    Server Side Template Injection
*    XML Injection

**Basic Attacks with simple explanations:** https://bit.ly/3eRyC1S

**Intermediate level materials but well explained, along side with labs and solutions:** https://bit.ly/3dFLjge

**Latest research on the web, mostly advanced stuff:** https://bit.ly/2XGf6zY

**Resources:**

[Portswigger](https://portswigger.net/web-security)
[PentesterLab](https://pentesterlab.com/exercises)
[Hacker101](https://ctf.hacker101.com/)

## Crypto

Πρόκειται για challenges που αφορούν το σπάσιμο αλγορίθμων κρυπτογράφησης ή τον εντοπισμό τρωτών σημείων σε αυτούς με σκοπό τη μετατροπή ενός κρυπτογραφημένου μηνύματος σε απλό κείμενο

Σε αυτήν την κατηγορία εμπίπτουν αλγόριθμοι κρυπτογράφησης όπως
*    RSA, Diffie-Hellman
*    AES/DES
*    Elliptic Curve
*    One-Time Pad
*    Hash Functions
*    Στα πολύ απλά Caesar,Vigenere,XOR κτλ

**Resources:**

[Cryptohack](https://cryptohack.org/)

[Krypton](https://overthewire.org/wargames/krypton/)

## Rev

Στη γενική περίπτωση σου δίνεται ένα εκτελέσιμο πρόγραμμα και καλείσαι να κατανοήσεις πώς λειτουργεί, ώστε να μπορέσεις να εξαγάγεις την τιμή κάποιων μεταβλητών, το input που πρέπει να δώσεις, ακόμα και το ίδιο το flag. Γενικά ό,τι αντιστρέφεται μπορεί να μπει σε rev chall.

Για την επίλυση rev challenges απαιτείται κατανόηση εννοιών όπως:

*    x86/ARM Assembly (exe,elf)
*    .NET
*    Malware analysis
*    Virtual Machine Binaries
*    Mobile Reversing

**Resources:**

(Learn Assembly / Reverse Engineering):

[Learn x86 Assembly](https://www.youtube.co/watch?v=rxsBghsrvpI&list=PLKK11Ligqitg9MOX3-0tFT1Rmh3uJp7kA)

[Another x86/Arm Course](https://0xinfection.github.io/reversing/)

[Reverse Engineering 101](https://malwareunicorn.org/workshops/re101.html#0)

[Reverse Engineering 102](https://malwareunicorn.org/workshops/re102.html#0)

[OpenSecurityTraining2](https://p.ost2.fyi/)

(Some TryHackMe Rooms):

[Windows x64 Assembly](https://tryhackme.com/room/win64assembly)

[Windows Reversing Intro](https://tryhackme.com/room/windowsreversingintro)

(Challenges):

[Begin.re](https://www.begin.re/)

[Crackmes.one](https://crackmes.one/)

(Books):

[Secrets Of Reverse Engineering](https://repo.zenk-security.com/Reversing%20.%20cracking/Reversing%20-%20Secrets%20Of%20Reverse%20Engineering%20(2005).pdf)

[Windows Internals Part 1](https://repo.zenk-security.com/Linux%20et%20systemes%20d.exploitations/Windows%20Internals%20Part%201_6th%20Edition.pdf)

    
## Forensics

Αφορά την εξαγωγή πληροφορίας από αρχεία καταγραφών, στεγανογραφίας, εικόνες συστήματος, malware, γενικά είναι το κομμάτι του καλού χάκερ που ψάχνει να βρει ποιος και πώς πραγματοποίησε μια επίθεση.

Περιλαμβάνει:

*    Pcap(ng)s
*    Docker forensics
*    Memory forensics
*    Stego

**Memory Forensics**

**Volatility (most preferred)**
https://github.com/volatilityfoundation/volatility
https://github.com/volatilityfoundation/volatility/wiki/Command-Reference
https://digital-forensics.sans.org/media/memory-forensics-cheat-sheet.pdf
https://book.hacktricks.xyz/generic-methodologies-and-resources/basic-forensic-methodology/memory-dump-analysis/volatility-cheatsheet

**Volatility**
Volatility Part 1: https://bit.ly/cheatsheet-part-1
Volatility Part 2: https://bit.ly/cheatsheet-part-2
Volatility Part 3: https://bit.ly/cheatsheet-part-3
Volatility Part 4: https://bit.ly/cheatsheet-part-4
Volatility Part 5: https://bit.ly/cheatsheet-part-5
Volatility Part 6: https://bit.ly/cheatsheet-part-6
Volatility Part 7: https://bit.ly/cheatsheet-part-7
Volatility Part 8: https://bit.ly/cheatsheet-part-8

**Volatility Training**
https://github.com/stuxnet999/MemLabs

**Resources:**
ENISA: https://bit.ly/enisa-resources

https://bit.ly/trail-of-bits-fore

https://bit.ly/ctf-guide-fore 

[CyberDefenders](https://cyberdefenders.org/blueteam-ctf-challenges/)

[Blueteamlabs](https://blueteamlabs.online/)

[LetsDefend](https://letsdefend.io/)

(Book) [The Art Of Memory Forensics](https://repo.zenk-security.com/Forensic/The%20Art%20of%20Memory%20Forensics%20-%20Detecting%20Malware%20and%20Threats%20in%20Windows,%20Linux,%20and%20Mac%20Memory%20(2014).pdf)

## Pwn

Στην κατηγορία αυτή (γνωστή και Binary Exploitation) στόχος είναι να μπορέσεις να εκμεταλλευτείς αδυναμίες και τρωτά σημεία στον κώδικα ενός εκτελέσιμου (binary) με σκοπό τις περισσότερες φορές να μπορέσεις να κάνεις spawn ένα shell σε κάποιο remote target. Οι αδυναμίες εδώ σχετίζονται κατά βάση με low level concepts όπως η μνήμη και το πώς αυτή δομείται, vulnerable system calls και αρκετά άλλα. Απαραίτητη προϋπόθεση βέβαια πριν κάνεις exploit κάποιο binary είναι, όπως και στο reverse, να κατανοήσεις τη λειτουργία του εκτελέσιμου προγράμματος. Επίσης αν σε ενδιαφέρει η συγκεκριμένη κατηγορία καλύτερα φρόντισε πρώτα να αποκτήσεις μια σχετική εξοικείωση με κάποιον debugger, καθώς σίγουρα θα τον χρειαστείς.

Περιλαμβάνει ενδεικτικά:

*    Buffer Overflows (Stack Smashing)
*    Format String Vulnerabilities
*    ROP Chains
*    Heap Exploitation

**Resources:**

(Learn Pwn):

[Live overflow binary exploitation series](https://www.youtube.com/playlist?list=PLhixgUqwRTjxglIswKp9mpkfPNfHkzyeN)

[OpenSecurityTraining2](https://p.ost2.fyi/)

[Exploit Development Class](https://samsclass.info/127/127_S20.shtml)

(Challenges):

[pwnable.xyz](https://pwnable.xyz/)

[ROP Emporium](https://ropemporium.com/)

(Books):

[Hacking: The Art Of Exploitation](https://repo.zenk-security.com/Magazine%20E-book/Hacking-%20The%20Art%20of%20Exploitation%20(2nd%20ed.%202008)%20-%20Erickson.pdf)

Επίσης καλό είναι να κοιτάξετε και τα tutorials για x86 Assembly που βρίσκονται στην κατηγορία rev.

## Misc

Πρόκειται για challenges που δεν εμπίπτουν σε κάποια συγκεκριμένη κατηγορία

Παραδείγματα:

*    Programming challenges
*    Audio/Video challenges

**Resources:**

[leetcode](https://leetcode.com/)


## Hardware

Όπως γίνεται φανερό και από τον τίτλο, στη συγκεκριμένη κατηγορία τα challenges απαιτούν την ενασχόληση με το hardware (για παράδειγμα κάποια πλακέτας) διαφόρων αρχιτεκτονικών καθώς και του τρόπου με τον οποίο τα διάφορα components του (για παράδειγμα τα περιφερειακά που πιθανώς έχει κάποιος μικροελεγκτής) αλληλεπιδρούν μεταξύ τους.

**Resources:**

[microcorruption](https://microcorruption.com/map?fbclid=IwAR02Z3AZJ2_VewRk7ueRYqzm71lKaXjaYcVhSV_G32tdlx9FnLLeP_jDWc8)

[Live Overflow hardware ctf (rhme2)](https://www.youtube.com/playlist?list=PLhixgUqwRTjwNaT40TqIIagv3b4_bfB7M)

## Cloud

Αφορά vulnerabilities σε συστήματα γνωστών cloud providers, όπως aws, google cloud. Προφανώς, τα vulnerabilities αφορούν user misconfigurations και όχι zero-day exploits :P. Οι cloud servers τρέχουν συνήθως σε Windows, οπότε είναι μια ενδιαφέρουσα κατηγορία για εξοικείωση με Windows συστήματα.

**Resources:**

[EKS Cluster Games (AWS)](https://eksclustergames.com/)

## Blockchain

Εδώ αναζητούμε vulnerabilities σε smart contracts που τρέχουν σε γνωστά δίκτυα όπως Etherium, Solana κτλ. Η εκμετάλλευση αυτών των vulnerabilites μπορεί να οδηγήσει σε compromise της αλυσίδας block, το οποίο σε πραγματικές συνθήκες θα σήμαινε μεγάλα οικονομική ζημία.

**Resources:**

(Learn Solidity) [CryptoZombies](https://cryptozombies.io/)

(Hacking) [Ethernaut](https://ethernaut.openzeppelin.com/)

## Machine Learning / AI

Το ML hacking αφορά την εκμετάλλευση ML models ώστε είτε να leakάρουν ευαίσθητες πληροφορίες για το μοντέλο(πχ prompt injection σε AI) είτε η επιλογή τέτοιων inputs ώστε το outcome του μοντέλου θα είναι το επιθυμητό για των attacker. Εδώ θα εντάσσαμε και το prompt injection σε LLMs όπως το chatGPT (ουσιαστικά δίνεις ένα κειμενάκι φτιαγμένο ώστε το LLM να leakάρει κάποια σημαντική πληροφορία).

**Resources**

(Learn ML) [Kaggle](https://www.kaggle.com/)

(Adversarial Machine Learning) [HackThisAI](https://github.com/JosephTLucas/HackThisAI)

(Prompt Injection) [Gandalf](https://gandalf.lakera.ai/)