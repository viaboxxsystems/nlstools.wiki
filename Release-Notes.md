# What's new in releases of nlstools?

# Release notes: nlstools
## 2.6.9-SNAPSHOT (current source)

## 2.6.8 (16.08.2017)
 - FIXED: review=true for empty texts will not get lost during Excel import/export
 - ADDED: Excel cell comments for empty or to-be-reviews entries
 - !new Feature ADDED!: support for typescript and ng2translate 
 - jettison upgrade to version 1.3.8 (setEscapeForwardSlashAlways(false))
 - upgraded mvn-plugins, groovy-all (2.4.6), commons-lang3 (2.4), ant (1.9.7), poi (3.14)
 - upgraded dependency from xstream version 1.4.7 to 1.4.9

## 2.6.7 (27.01.2016)
  - Improvement: using File instead of String in many tasks. 
  support added to filter by bundle-names in MergeLocaleTask. 
  defaulting to "all locales" when no specific locales given in many tasks.
  - support bundle-name-filtering for DiffMergeLocaleTask and MergeLocaleTask

## 2.6.6 (05.01.2016)
  - support for Groovy method getSQL_DOMAIN() in generated Msg enum.

## 2.6.5 (30.12.2015)
  - some utility methods on Msg trait and a unit test, e.g. classBundleAndCode, classDotCode, getClassDotCode(args)

## 2.6.4 (27.11.2015)
  - Excel- and XML-Format have column/element "Alias"
  - support for aliases per entry
  - generate description and aliases into java / groovy interface (not yet into flex interface)
  - changed SQL for oracle and postgres
  - example for postgres SQL schema provided
  - fixed NPE in ConvertBundlesTask when options is null

## 2.6.3
  - new option attribute for convertbundles task, value "-no-texts"
   to store bundles JSON or XML without the texts (only the bundles and their attributes, not the texts)

## 2.6.2 (24.11.2015)
  - supporting sql oracle and postgres dialect
  - supporting groovy-enum
  - runtime class Msg (groovy)
  - groovy compiler added to build (optional)
  - BUILD with JAVA 8

## 2.6.1 (27.11.2014)

  - fixed potential NullPointerExceptions when some bundles
  in the source file have no interfaceName or sqlDomain

## 2.6 (6.11.2014)

  - feature to write angularJS json files with writeJson="angular" or "angular_pretty"
  - changed readme.txt, mentioned 2014 and jdk1.7

## 2.5.9 (4.4.2013)

  - new API: MBPersistencer.forURL(string), load(InputStream)
  - using poi 3.9 (optional)
  - maven-plugins upgrade
  - poi, jettision upgrade

## 2.5.8 (16.11.2012)

  - Issue 1 fixed
  - Issue 2 fixed
  - upgrade junit 4.8.2 -> 4.11, jettison 1.3.1 -> 1.3.2, commons-io 2.3 -> 2.4, xstream 1.4.2 -> 1.4.3

## 2.5.7 (05.09.2012)

  - empty text-entries in xml bundle file will be stored as excel cell with grey-background color for indication. this helps to distinguish between empty values and missing values.

## 2.5.6

  this release does not exist

## 2.5.5 (17.08.2012)

  - new attribute "exampleLocale" in MessageBundleTask, used to select a locale as example in the generated java- or flex-interface

## 2.5.4 (16.08.2012)

  - fixed MessageBundleTask: parent-locale-lookup did not work for locales with Country/Variant.
  - new attribute "merged" in MessageBundleTask

## 2.5.3 (16.05.2012)

  - upgraded 3rdparty dependencies

## 2.5.2 (10.08.2011)

  - flex and java interface contains a non-empty example value in comment

## 2.5.1 (27.07.2011)

  - "fromCharset" attribute in Property2XMLConverterTask to support UTF-8 properties files used in Grails projects
  - "toCharset" attribute in MessageBundleTask to support UTF-8 properties files used in Grails projects
  - dependency to ant with scope=provided to avoid version conflicts (for grails projects using nlstools)

## 2.5.0 (21.07.2011)

  - Changed package names from com.google to de.viaboxx
  - Published artifacts to maven central.
  
You can create a dependency in your maven pom to use nlstools:

```
<dependency>
  <groupId>de.viaboxx</groupId>
  <artifactId>nlstools</artifactId>
  <version>2.5.0</version>
</dependency>
```

## 2.4.0 (29.12.2010)

  - Nls Tools separated from annomark.jar
  - Excel-File support as an alternative for XML-Files in all ant-tasks
  - code separated, packages reorganized, google-code site created from http://code.google.com/p/agimatec-tools/wiki/NLSTools
  - ConvertBundlesTask = convert between different formats (XML/Excel/JSON)


Features:
  - MessageBundleTask = generate Java or Flex Interface, properties for Java or Flex from a resource bundle (xml or excel file)
  - AddLocaleTask = modify resource bundle by adding a new language
  - CompareBundlesTask = find missing keys, compare two bundles
  - ListChangesTask = show differences in translations, compare two bundles
  - CopyBundlesTask = copy bundles into zip file or directory
  - FillLocaleTask = Fill missing keys in a locale with values from another locale.
  - LocaleSanityCheckerTask = Checks files for obvious errors like missing translations
  - MergeLocaleTask = takes two bundles and merges new locales in one file into another
  - OptimizeBundlesTask = analyze texts remove all that have an equal translation in a "common" bundle
  - Property2XMLConverterTask = create xml bundle from properties file (reverse generation)
  - UpdateBundlesTask = update xml files from bundles in a zip file