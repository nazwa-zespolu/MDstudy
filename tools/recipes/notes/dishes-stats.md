# Lista dań — statystyki

Wygenerowane przez `npm run dishes:stats` z `data/dishes.jsonl`. Siatka i ograniczenia: sekcja 5 `recipe_module/recipe-dataset.md`.

**1840 dań**, 136 kotwic, 290 komórek (śr. 6.3 dania na komórkę). Klasyki (`classic: true`): 665 (36.1%).

## Posiłki

| posiłek | dania | udział |
| --- | --- | --- |
| śniadanie | 174 | 9.5% |
| obiad | 803 | 43.6% |
| kolacja | 588 | 32.0% |
| przekąska-deser | 275 | 14.9% |

## Kuchnie

Polska i domowa razem: **888 (48.3%)**, cel ok. 50%.

| kuchnia | dania | udział |
| --- | --- | --- |
| polska | 477 | 25.9% |
| domowa | 411 | 22.3% |
| włoska | 235 | 12.8% |
| francuska | 96 | 5.2% |
| amerykańska | 90 | 4.9% |
| chińska | 61 | 3.3% |
| grecka | 54 | 2.9% |
| bliskowschodnia | 43 | 2.3% |
| indyjska | 41 | 2.2% |
| meksykańska | 40 | 2.2% |
| hiszpańska | 38 | 2.1% |
| brytyjska | 36 | 2.0% |
| japońska | 34 | 1.8% |
| niemiecka | 21 | 1.1% |
| turecka | 19 | 1.0% |
| tajska | 18 | 1.0% |
| skandynawska | 15 | 0.8% |
| północnoafrykańska | 14 | 0.8% |
| węgierska | 13 | 0.7% |
| rosyjska | 13 | 0.7% |
| koreańska | 12 | 0.7% |
| bałkańska | 12 | 0.7% |
| wietnamska | 10 | 0.5% |
| południowoamerykańska | 9 | 0.5% |
| czeska | 5 | 0.3% |
| ukraińska | 5 | 0.3% |
| portugalska | 4 | 0.2% |
| żydowska | 3 | 0.2% |
| karaibska | 3 | 0.2% |
| indonezyjska | 2 | 0.1% |
| austriacka | 2 | 0.1% |
| litewska | 2 | 0.1% |
| gruzińska | 2 | 0.1% |

## Dieta (szacunek z tytułów)

Oznaczenie nadane przy pisaniu tytułu (`m`/`v`/`w` w `.cache/dishes-raw/`), nie wyliczone ze składników. Prawdziwą dietę wylicza krok 3 ze składników przepisu; tytuły typu „Pierogi ruskie” mogą w przepisie dostać np. skwarki.

|  | dania | udział | cel |
| --- | --- | --- | --- |
| wegetariańskie (z wegańskimi) | 957 | 52.0% | ok. 30% |
| w tym wegańskie | 300 | 16.3% | ok. 10% |
| z mięsem lub rybą | 883 | 48.0% |  |

## Grupy kotwic

| grupa | kotwice | dania |
| --- | --- | --- |
| mięso | 15 | 175 |
| ryby | 14 | 159 |
| warzywa | 49 | 683 |
| nabiał | 24 | 388 |
| zboża | 15 | 191 |
| strączkowe | 8 | 98 |
| jaja | 1 | 29 |
| makarony | 10 | 117 |

## Kotwice z najmniejszą liczbą dań

| kotwica | nazwa | posiłki w siatce | dania |
| --- | --- | --- | --- |
| `en:beef-livers` | wątróbka wołowa | obiad | 6 |
| `en:chards` | botwina | obiad | 6 |
| `en:dried-peas` | groch | obiad | 6 |
| `en:geese` | gęś | obiad | 6 |
| `en:gizzards` | żołądki drobiowe | obiad | 6 |
| `en:groats` | kasza | obiad | 6 |
| `en:pike-perch` | sandacz | obiad | 6 |
| `en:rices-for-risotto` | ryż do risotto | obiad | 6 |
| `en:tilapia` | tilapia | obiad | 6 |
| `en:tomato-purees` | passata | obiad | 6 |
| `en:artichokes` | karczoch | obiad | 7 |
| `en:canned-tomatoes` | pomidory z puszki | obiad | 7 |
| `en:corn-salad` | roszponka | kolacja | 7 |
| `en:endives` | cykoria | kolacja | 7 |
| `en:fennel-bulbs` | fenkuł | obiad | 7 |
| `en:gilthead-seabream` | dorada | obiad | 7 |
| `en:mussels` | małż | obiad | 7 |
| `en:rabbit-meat` | królik | obiad | 7 |
| `en:basmati-rices` | ryż basmati | obiad | 8 |
| `en:carp` | karp | obiad | 8 |

## Komórki poniżej 6 dań

Brak.

## Pominięte kotwice

| kotwica | nazwa | powód |
| --- | --- | --- |
| `en:canned-peas` | groszek konserwowy | składnik pomocniczy sałatek; dania niesie groszek zielony |
| `en:tomato-pastes` | koncentrat pomidorowy | składnik pomocniczy sosów |
| `en:mixtures-of-vegetables-for-broth` | włoszczyzna | baza zup; zupy mają kotwicę w mięsie lub warzywie głównym |
| `en:sprouts` | kiełki | dodatek do kanapek i sałatek |
| `en:frozen-potato-fries` | frytki | półprodukt; dania niesie ziemniak |
| `en:mixed-vegetables` | mieszanka warzyw | mrożonka pomocnicza; dania niosą konkretne warzywa |
| `en:garden-cress` | rzeżucha | dodatek do jajek i kanapek; dania niesie jajko |
| `en:bran` | otręby | dodatek do pieczywa i musli, nie niesie dania |
| `en:rye-flours` | mąka żytnia | mąka do pieczenia i zakwasu; żurek ma kotwicę w kiełbasie (spoza siatki) |
| `en:rice-flours` | mąka ryżowa | mąka pomocnicza (zagęszczanie, panierka) |
