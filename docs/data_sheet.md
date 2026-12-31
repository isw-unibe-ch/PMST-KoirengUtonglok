Data set name: PMST Utonglok Koireng

Data set developer(s): Susie Kanshouwa, Antonia Pauly, Sandra Auderset

Data sheet author(s): Susie Kanshouwa, Sandra Auderset

Others who contributed to this document: R. Chongnoi Koireng, R. Dona Koireng, S.R. Rangchuong Koren


# Motivation

**For what purpose was the data set created?**

This data set was created to investigate the dynamics of person marking in Utonglok Koireng and other South-Central Trans-Himalayan languages.
Further background and motivation can be found in Auderset et al. 2026.

**Who created the data set (for example, which team, research group) and on behalf of which entity (for example, company, institution, organization)?**

The data set was created by a team of researchers at the Department of Linguistics at the University of Bern (PI Linda Konnerth) in collaboration with local linguists and language experts in Northeast India.

**Who funded the creation of the data set?**

This work is funded by SNSF (Swiss National Science Foundation) Grant 10000946 to Linda Konnerth at the University of Bern.


# Composition

This Paralex data set documents paradigms of inflected verb forms as well as pronouns.

**Are forms given as orthographic, phonetic, and or phonemic sequences ?**

Forms are provided as orthographic and phonemic sequences.
The orthography is either the practical one used by the community or a version of the IPA used by linguists and language experts.
For Utonglok Koireng, it is a version of the community orthography used by speakers.

**How many instances are there in total?**

* Number of inflected forms: 233
* Number of unique inflected forms: 80
* Number of unique scenarios (person, number, TAM, polarity combinations): 163
* Number of inflected forms per paradigm and subparadigm:

|paradigm |variants_tag |paradigm_tag  |  n|
|:--------|:------------|:-------------|--:|
|pron     |unspecified  |              |  7|
|fut.aff  |unspecified  |certain_fut   | 39|
|fut.aff  |unspecified  |uncertain_fut | 39|
|fut.neg  |unspecified  |              | 39|
|nfut.aff |unspecified  |              | 39|
|nfut.neg |formal       |              | 31|
|nfut.neg |informal     |              | 31|
|nfut.neg |unspecified  |              |  8|


**Language varieties**

* BCP-47 language tag: NA
* Glottocode: koir1240
* Language variety description: Koireng is an endangered language spoken in Manipur in northeast India. According to Devi 2013 (4), the Koirengs are found in eleven locations: Utonglok, Sadu Koireng, Nurathel, Iril Mapal, Ekpan, Tarung, Kamu Koireng, Longa Koireng, Awang Longa Koireng, Tarung in Thangmeiband and Ngairong. Their total population according to the 2001 census is around 1487 (Singh 2010). The Glottocode refers to Koireng in general, not specifically to the Utonglok variety.

**Does the data pertain to specific dialects, geographical locations, genre, etc?**

This data was collected from two native speakers of Utonglok Koireng village, located in Kangpokpi district of Manipur. Tt was also crossed-checked and verified by another speaker who is from Longa Koireng, but knows the Utonglok variety.

**Does the data set contain all possible instances or is it a sample (not necessarily random) of instances from a larger set?**

The data set contains all person forms found in the language, both verbal indexes and pronouns. Hortative forms were not included in the data set (see below for explanation).

**Is any information missing from individual instances?**

No.

**Are there any errors, sources of noise, or redundancies in the data set?**

No.

**Is the data set self-contained, or does it link to or otherwise rely on external resources (for example, websites, tweets, other data sets)?**

The data set is self-contained.

**If linking to vocabularies from other databases (such as databases of features, cells, sounds, languages, or online dictionaries), were there any complex decisions in the matching of entries from this data set to those of the vocabularies (eg. inexact language code) ?**

NA

**Does the data set contain data that might be considered confidential (for example, data that is protected by legal privilege or by doctor-patient confidentiality, data that includes the content of individuals' non-public communications)?**

The data set pertains to small or indigenous language communities, namely those of the Koireng people.
The data are published here with the consent of the community.


# Collection process

**What is provenance for each table (lexemes, cells, forms, frequencies, sounds, features), as well as for segmentation marks if any ? Are any information derived from other data sets?**

The data comes from fieldwork conducted by Susie Kanshouwa. Specific forms were taken from a combination of a text corpus, elicitation, and field notes. This work also forms the basis for the segmentation.

**How were paradigms separated (eg. in the case of homonyms or variants)? What theoretical or practical choices were made?**

Design principles and theoretical choices implemented for this data set are explained in Auderset et al. 2026.

**How was the paradigm structure (set and labels of paradigm cells) decided? What theoretical or practical choices were made?**

Design principles and theoretical choices implemented for this data set are explained in Auderset et al. 2026.

**What is the expertise of the contributors with the documented language?**

Susie Kanshouwa: linguist specializing in South-Central Trans-Himalayan languages, currently working on a documentation project of Kom language and varieties

R. Chongnoi Koireng, R. Dona Koireng, S.R. Rangchuong Koren: native speakers (language consultants)

**Who was involved in the data collection process (for example, students, crowdworkers, contractors) and how were they compensated (for example, how much were crowdworkers paid)?**

Only the contributors listed at the beginning of this file.

**Over what timeframe was the data collected?**

The data was collected predominantly in December 2025 and May and August 2026.


# Preprocessing/cleaning/labeling

**How were the inflected forms obtained?**

All forms were collected from speakers (see above).

**How were the phonological or phonemic transcriptions obtained?**

The phonological transcriptions were generated with the qlcData package in R using an orthography profile that maps graphemes to IPA.
The mappings are based on the phonological analysis of the language.

**If relevant, how were the forms segmented?**

Manually based on expert knowledge.

**Was any preprocessing/cleaning/labeling of the data done (for example, discretization or bucketing, tokenization, part-of-speech tagging, SIFT feature extraction, removal of instances, processing of missing values, cleaning of labels, mapping between vocabularies, etc)?**

No.

**Was the "raw" data saved in addition to the preprocessed/cleaned/labeled data (for example, to support unanticipated future uses)?**

Yes (not publicly available yet).

**Is the software that was used to preprocess/clean/label the data available?**

The data was prepared for Paralex with the open source software R using RStudio.


# Uses

**Has the data set been used for any published work already?**

No.

**What (other) tasks could the data set be used for?**

It can be used for descriptive and comparative analyses.

**Are there tasks for which the data set should not be used?**

No.


# Distribution

**Will the data set be distributed to third parties outside of the entity (for example, company, institution, organization) on behalf of which the data set was created?**

No.

**How will the data set be distributed (for example, tarball on website, API, GitHub)?**

The data set is available on GitHub at https://github.com/isw-unibe-ch.

**Will the data set be distributed under a copyright or other intellectual property (IP) license, and/or under applicable terms of use (ToU)?**

The data set is distributed under a CC-BY-SA 4.0 license.


# Maintenance

**If others want to extend/augment/build on/contribute to the data set, is there a mechanism for them to do so?**

For suggestions or error reports please open an issue on GitHub.