# Statistics

This is a page to track some categories and log their size. This is used to create indicators for impact on the different projects.

To get numbers for base modules and the documentation and test cases, templates are added to the system messages `scribunto-doc-page-show` and `scribunto-doc-page-does-not-exist`. The templates will add the module to the actual categories, and then intersections can be made on those categories to get the actual numbers.

At nowiki those templates are [w:no:grunnmoduler](https://no.wikipedia.org/wiki/Template:Grunnmoduler) (base modules), [w:no:grunnmoduler med dokumentasjon](https://no.wikipedia.org/wiki/Template:Grunnmoduler_med_dokumentasjon) (base modules with documentation), and [w:no:grunnmoduler med testtilfeller](https://no.wikipedia.org/wiki/Template:Grunnmoduler_med_testtilfeller) (base modules with test cases).

Use *Category tree intersection* to do further drill-down, for example «[wmflabs:catscan3:grunnmoduler med testtilfeller *and* grunnmoduler med dokumentasjon](http://tools.wmflabs.org/catscan3/quick_intersection.php?lang=no&project=wikipedia&cats=Grunnmoduler+med+testtilfeller%0D%0AGrunnmoduler+med+dokumentasjon&ns=828&depth=4&max=1000&start=0&format=html&callback=&norun&norun)».

## Items

; Templates
* [Template:Categorize base module](https://wikidata.org/wiki/Q24265477)
* [Template:Categorize base module with test cases](https://wikidata.org/wiki/Q24265631)
* [Template:Categorize base module with documentation](https://wikidata.org/wiki/Q24265627)
; Categories
* [Category:Base modules](https://wikidata.org/wiki/Q24265479)
* [Category:Base modules with test cases](https://wikidata.org/wiki/Q24265191)
* [Category:Base modules with documentation](https://wikidata.org/wiki/Q24265767)

## Categories

{| class="wikitable"
!Project
!Modules
!Documentation
!Testcases
|-
| [dawiki](https://da.wikipedia.org)
| [Grundmoduler](https://da.wikipedia.org/wiki/Category:Grundmoduler)
| [Grundmoduler med dokumentation](https://da.wikipedia.org/wiki/Category:Grundmoduler_med_dokumentation)
| [med testtilfælder Grundmoduler med testtilfælder](https://da.wikipedia.org/wiki/Category:Grundmoduler)
|-
| [dewiki](https://de.wikipedia.org)
| ?
| [Wikipedia:Lua/Modul/Dokumentation](https://de.wikipedia.org/wiki/Kategorie:Wikipedia:Lua/Modul/Dokumentation)
| [Wikipedia:Lua/Modul/Testseite](https://de.wikipedia.org/wiki/Kategorie:Wikipedia:Lua/Modul/Testseite)
|-
| [enwiki](https://en.wikipedia.org)
| [Base modules](https://en.wikipedia.org/wiki/Category:Base_modules)
| [Base modules with documentation](https://en.wikipedia.org/wiki/Category:Base_modules_with_documentation)
| [Base modules with test cases](https://en.wikipedia.org/wiki/Category:Base_modules_with_test_cases)
|-
| [nowiki](https://no.wikipedia.org)
| [Grunnmoduler](https://no.wikipedia.org/wiki/Category:Grunnmoduler)
| [Grunnmoduler med dokumentasjon](https://no.wikipedia.org/wiki/Category:Grunnmoduler_med_dokumentasjon)
| [Grunnmoduler med testtilfeller](https://no.wikipedia.org/wiki/Category:Grunnmoduler_med_testtilfeller)
|-
| [nnwiki](https://nn.wikipedia.org)
| [Grunnmodular](https://nn.wikipedia.org/wiki/Category:Grunnmodular)
| [Grunnmodular med dokumentasjon](https://nn.wikipedia.org/wiki/Category:Grunnmodular_med_dokumentasjon)
| [Grunnmodular med testtilfeller](https://nn.wikipedia.org/wiki/Category:Grunnmodular_med_testtilfeller)
|-
| [svwiki](https://sv.wikipedia.org)
| [Basmoduler](https://sv.wikipedia.org/wiki/Category:Basmoduler)
| [Basmoduler med dokumentation](https://sv.wikipedia.org/wiki/Category:Basmoduler_med_dokumentation)
| [Basmoduler med testfall](https://sv.wikipedia.org/wiki/Category:Basmoduler_med_testfall)
|}

## Numbers

Unfortunately numbers for only a single site was available.

### Norwegian (bokmål) Wikipedia

{|class="wikitable"
! colspan="6" | nowiki
|-
!Date
! Modules
! colspan="2" |Documentation
! colspan="2" |Testcases
|-
| 2016-06-01 || 138 || 98 || 71.0 % || 16 || 11.6 %
|}
