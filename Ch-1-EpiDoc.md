## SunoikisisDC Digital Approaches to Cultural Heritage, Spring 2023
## Session 1: Object description and process in EpiDoc

Thursday January 19, 2023, starting at 16:00 GMT = 17:00 CET (for 90 minutes)

**Convenors**: Gabriel Bodard (University of London), Martina Filosa (University of Cologne), Usama Gad (Ain Shams University, Cairo)

**Youtube link**: https://youtu.be/o55W_PHlkyI

**Slides**: t[Download slides (PDF)](https://github.com/SunoikisisDC/SunoikisisDC-2022-2023/raw/main/slides/spring/1-Object-description-and-process.pdf)

### Outline

This session introduces the EpiDoc encoding scheme and toolset for recording and publishing text and descriptions of ancient material texts, in particular on inscriptions and related objects such as papyri, seals, stamps and coins. We discuss the features of an ancient text-bearing object that are important to record in transparent and machine-readable form, including description, history, prior scholarship, translation, process and use of standards. Students will have an opportunity to encode some objects in XML themselves and think about features that are not clearly documented in EpiDoc guidance.

### Seminar readings

* G. Bodard & P. Yordanova. 2020. “Publication, Testing and Visualization with EFES: A tool for all stages of the EpiDoc editing process.” _Studia Digitalia Universitatis Babeș-Bolyai_ 65.1 (2020), pp. 17–35. Available: https://doi.org/10.24193/subbdigitalia.2020.1.02
* M. Filosa, A. Sopracasa, S. Stoyanova. 2020. “The Digital Enhancement of a Discipline: Byzantine Sigillography and Digital Humanities.” _magazén: International Journal for Digital and Public Humanities_ 1-1, 101–128. Available: http://doi.org/10.30687/mag//2020/01/006.

### Further reading

* Lisa Anderson & Heidi Wendt. 2014. "Ancient Relationships, Modern Intellectual Horizons: The practical challenges and possibilities of encoding Greek and Latin inscriptions." In ed. M.T. Rutz & M.M. Kersel, _Archaeologies of Text: Archaeology, Technology, and Ethics._ Oxbow Books (Joukowsky Institute Publication 6). Pp. 164–175.
* Monica Berti. 2019. "Historical Fragmentary Texts in the Digital Age." In ed. Berti, _Digital Classical Philology: Ancient Greek and Latin in the Digital Revolution_, pp. 257–276. Available: https://doi.org/10.1515/9783110599572-015
* Antonio E. Felle & Norbert Zimmermann. 2014. “Epigraphy, Art History, Archaelogy: A Case of Interaction between Research Projects: The Epigraphic Database Bari (UniBa, Italy) and the Domitilla Projekt (ÖAW, Austria).” In Orlandi, Santucci et al. (edd.) _Information Technologies for Epigraphy and Cultural Heritage Proceedings of the First EAGLE International Conference_. Pp. 95–116. Available: http://www.eagle-network.eu/wp-content/uploads/2015/01/Paris-Conference-Proceedings.pdf
* Martina Filosa & Alessio Sopracasa. 2020. "Encoding Byzantine Seals: SigiDoc." In _Proceedings of the 9th Conference of AIUCD (15-17 January, 2020)._ Available: https://aiucd2020.unicatt.it/aiucd-Sopracasa_Filosa.pdf
* Julia Flanders & Scott Hamlin. 2013. "TAPAS: Building a TEI Publishing and Repository Service." _Journal of the Text Encoding Initiative_ 5. Available: https://doi.org/10.4000/jtei.788
* Gad, U. 2019. “Decolonizing the Troubled Archive of Egyptian Papyri.” _Everyday Orientalism_. Available: https://everydayorientalism.wordpress.com/2019/08/05/decolonizing-papyrology/
* Mazza, R. 2021. “Descriptions and the Materiality of Texts.” _Qualitative Research_ 21-3, 376-393. Available: http://doi.org/10.1177/1468794121992736
* Nicola Reggiani. 2017. “Cataloguing Metadata.” in _Digital Papyrology I: Methods, Tools and Trends_. De Gruyter. Pp. 37–117. Available: https://doi.org/10.1515/9783110547474-003

### Other resources

* [EpiDoc Guidelines](https://epidoc.stoa.org/gl/latest/)
* [EpiDoc training videos](https://github.com/EpiDoc/Tutorials/wiki/All-tutorials)
* [Description and History Quick-reference sheet](https://github.com/EpiDoc/Training-materials/raw/master/Quickrefs/structure-cheatsheet.pdf)

### Exercise

1. In preparation for this session, you should install and activate the 30-day free trial version of the [Oxygen XML Editor](https://www.oxygenxml.com/xml_editor/download_oxygenxml_editor.html).
   * (If you prefer not to install the trial version of Oxygen, you may also work with [Sublime Text Editor](https://www.sublimetext.com/) or [Atom Editor](https://atom.io/), or even a simple text editor on your computer.)
1. Starting with a copy of the [EpiDoc XML Template](https://sourceforge.net/p/epidoc/code/HEAD/tree/trunk/guidelines/xml/ex-epidoctemplate.xml?format=raw) for each new document, create EpiDoc files for 2 or 3 inscriptions, papyri, seals or other text-bearing objects of your choice.
   * Possible sources of inscriptions:
     * Latin inscriptions: [EDH](https://edh-www.adw.uni-heidelberg.de/home/), [EDR](http://www.edr-edr.it/). Suggestions: [HD000063](https://edh-www.adw.uni-heidelberg.de/edh/inschrift/HD000063), [HD000319](https://edh-www.adw.uni-heidelberg.de/edh/inschrift/HD000319), [EDR000014](http://www.edr-edr.it/edr_programmi/res_complex_comune.php?id_nr=EDR000014), [EDR000015](http://www.edr-edr.it/edr_programmi/res_complex_comune.php?do=book&id_nr=EDR000015).
     * Greek inscriptions: [PHI](https://inscriptions.packhum.org/), [AIUK collections on AIO](https://www.atticinscriptions.com/browse/bysource/). Suggestions: [PH2302](https://inscriptions.packhum.org/text/2302), [PH334064](https://inscriptions.packhum.org/text/334064), [AIUK 2 no. 5](https://www.atticinscriptions.com/inscription/AIUK2/5?text_type=greek), [AIUK 2 no. 8](https://www.atticinscriptions.com/inscription/AIUK2/8?text_type=greek).
     * Papyri: [Papyri.info](http://papyri.info). Suggestions: [BGU 1.4](http://papyri.info/ddbdp/bgu;1;4), [P.Oxy 5364](http://papyri.info/ddbdp/p.oxy;83;5364).
1. As discussed in this session, focus on the "Manuscript Description" features of the edition. Encode as many of the features of object description, document history, and other metadata as you can find.
   * The EpiDoc [Structure Quick Reference](https://svn.code.sf.net/p/epidoc/code/trunk/guidelines/msword/structure-cheatsheet.pdf) (PDF) will be a useful guide to encoding
   * For more detail, see EpiDoc Guidelines section on [Descriptive and Historical data](https://epidoc.stoa.org/gl/dev/app-allsupp.html)
   * If you want to see some examples of already marked-up inscriptions, you may visit [IGCyr](https://igcyr.unibo.it/), or [IOSPE](https://iospe.kcl.ac.uk/), or [CGRN](http://cgrn.ulg.ac.be/).
1. Further questions to address:
   1. What features of the history and description of this object are not explicitly recorded in the standard edition of this inscription?
   1. What further information would you like to know? Where, if anywhere, might this be found?
   1. What features of history, provenance, procedural metadata and encoding do you not know how to mark up in EpiDoc? Where would you expect to find this missing information?
   1. Did you find any publications or editions that did adequately record the intellectual property and other ethical historical features discussed in this session?
