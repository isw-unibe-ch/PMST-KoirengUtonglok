# Person Marking in South-Central Trans-Himalayan: Utonglok Koireng

This PARALEX set contains person markers in Utonglok Koireng, including inflected verbal forms and pronouns. It constitutes part of the PMST (Person Marking in South-Central Trans-Himalayan) database.
The PMST database is a collection of person forms from a broad sample of South-Central Trans-Himalayan languages collected with a common methodology and published as PARALEX sets. PMST sets can be used both for describing and analyzing language-internal distributions and for comparison of person forms.

The general design principles of PMST are described in Auderset et al. 2026. Files and columns are described here only where they deviate from the PARALEX standard.
For more details about the data, please consult the data\_sheet.md in the docs folder.

* PMST diverges most from the PARALEX standard and design principles in that the verb forms are abstract and do not contain a lexical verb stem. In its place, we use Σ as a placeholder (as is common in Trans-Himalayan linguistics). This means that the data set cannot be used to study variation in verb stems or inflectional classes.
* The source\_form column in the forms file contains the data exactly as it appears in the source. This may include a lexical verb stem (listed in lexemes). In the orthographic and phonological representation, the lexical verb is replaced by a Σ. This placeholder also appears in the graphemes and sounds files for validation purposes.
* The lexemes file is kept relatively minimal and only lists each lexical stem in orthographic form and its meaning. This is because we do not always have access to forms with stems. For pronouns, "no\_stem" is indicated in the lexeme column in the forms file and verb forms without a stem are labeled "abstract\_entry". These are also listed in the lexemes file (for validation purposes).
* To facilitate comparison across PMST data sets, each file has an additional column with a language identifier. This means that files can be combined from different PMST sets without losing information.
* The morphs file contains a list of all morphs that appear in the data set (apart from the stem) in tokenized IPA. For each morph there is a list of all the forms and cells it appears in.
* The docs folder contains the data sheet with more extensive description of how the data was gathered. It also contains csv tables with matrix layouts of the paradigms (similar to what we usually find in published sources) and a plot showing the distribution of each morph across most relevant grammatical categories.

## Additional information specific to Utonglok Koireng

* Tone: Tone is unmarked, as tonal analysis is still pending.

* Mapping between database paradigm labels and Utonglok Koireng descriptive labels based on Singh 2010:
  * Database label = Language-specific descriptive label
  * fut.aff = future affirmative
  * fut.neg = future negative
  * nfut.aff = simple (present) aspect
  * nfut.neg = simple (present) negative

* For elicitation, Meiteilon (the lingua franca of Manipur) was used. The Meiteilon forms used to elicit the four types of paradigms are exemplified as follows:

  * 1SG.FA	*ei chatkani* (I will go)
  * 1SG.FN	*ei chatloi* (I will not go)
  * 1SG.NFA	*ei chatle* (I go)
  * 1SG.NFN	*ei chatte* (I didn't go)
  
* Transcription: What is transcribed as \[a] may obscure a phonemic vowel length distinction or a distinction between \[a] and \[ə] (schwa). Since the phonology of the language is still not yet described, for the time being, we only use \[a]. This is subject to further phonological analyses.

* Variation in this data set:
  a) Formal vs. informal in non-future negative: The coda -k of the negative marker -mak is sometimes dropped in fast/informal speech in all non-future negative paradigms, except in 3SG > 1/2/3. The informal forms are used in daily colloquial speech, whereas the formal ones are used in hyper-articulated speech or in formal events like community events/meetings/gatherings and also in writing.

    * 1PLE-2PL.NFN
    ni-mu-mak-ung (formal)
    ni-mu-ma-ung (informal)
    * 2PL-1SG.NFN
    ni-mu-mak-chi-u (formal)
    ni-mu-ma-chi-u (informal)
    * 3PL.NFN
    che-mak-u (formal)
    che-ma-u (informal)
  
  b) In future affirmative forms, speakers make a distinction between certain and uncertain future. According to both consultants, forms with *-sik* imply surety/certainty/confidence, i.e., the action/event must take place or happen for sure. This form is also used in the Sadu Koireng variety (Devi 2013: 269). Forms with *-ng* and *-te* simply imply that an action/event will/might take place, but there is no certainty. The consultants report that the latter is the default form used in daily colloquial speech in Utonglok. But since we could not verify whether *-sik* is a dialect variant or an emphatic form from the same variety, we tag both forms as "unspecified" and use the "certain future" and "uncertain future" tags to indicate this distinction.

    * 1PLE-2PL.FA
    ni-mung-kin-te (uncertain\_fut)
    ni-mu-sik-kinni (certain\_fut)
    * 2PL-1PLE.FA
    ni-mung-nin-te (uncertain\_fut)
    ni-mu-sik-ninni (certain\_fut)
    * 3PL-1PLE.FA
    ni-mung-an-te (uncertain\_fut)
    ni-mu-sik-anni (certain\_fut)

  * N.B.: Optional future marker: One of the consultants occasionally produces forms without any future marker in future contexts. According to this consultant, younger speakers and children sometimes drop the marker *-ng* in fast/informal speech, and the interlocutors will still understand the meaning. However, we could not verify this claim with other consultants, and we have no information about the functional context of this variation. Thus, we have not included these forms in the data set. Further study is needed.

    * 2SG-3SG.FA
    mung-ni-te (unspecified)
    mu-ni-te -> future not marked
    * 3SG-1SG.FA
    ni-mung-a-te (unspecified)
    ni-mu-a-te -> future not marked
    * 3PL-2SG.FA
    ni-mung-an-te (unspecified)
    ni-mu-an-te	-> future not marked


## References

Auderset, Sandra, Hunter L. Brown, Jonathan Reich, Pascal Gerber, Muhammad Zakaria, and Linda Konnerth. 2026. “A Database of Person Marking in South-Central Trans-Himalayan”. *Journal of Open Humanities Data* 12 (1): 58. https://doi.org/10.5334/johd.505.

Devi, Waikhom Kunjalata. 2013. A Descriptive Grammar of Sadu Koireng. PhD thesis. Canchipur: Manipur University

Singh, Chungkham Yashawanta. 2010. *Koireng Grammar*. New Delhi: Akansha Publishing House