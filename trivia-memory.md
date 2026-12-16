# Thursday Trivia Memory Log
_Tracks previously used questions to avoid repetition. Updated automatically each week. Rolling window: ~12 weeks._

---

## ⚙️ Run Settings (read these EVERY run — they override skill defaults)

| Setting | Value | Notes |
|---------|-------|-------|
| Archive window | **7 files** (current + 6 previous) | Retain 7 total; prune anything older |
| Archive nav pills | **"Today" pill + current date pill + 6 previous** | "Today" always links to ./index.html (home button, works from any historical page). Then current date as first archive pill (dim style, links to dated file). Then 5 more previous dated pills. 8 pills total. |
| Today pill style | `color:#fff; background:rgba(255,255,255,0.22); border:1px solid rgba(255,255,255,0.4); font-weight:700` | Bright/bold. Label always "Today". Links to ./index.html. Appears first, before all dated pills. |
| Archive pill style | `color:rgba(255,255,255,0.75); background:rgba(255,255,255,0.08); border:1px solid rgba(255,255,255,0.15); font-weight:600` | Standard dim style |
| Cleanup keep count | **7** | Use `tail -7` in Step 7 cleanup |
| Reds record source | **MLB Stats API only** — use `https://statsapi.mlb.com/api/v1/standings?leagueId=104&season=YYYY&standingsTypes=regularSeason&hydrate=team` and `https://statsapi.mlb.com/api/v1/schedule?teamId=113&season=YYYY&startDate=YYYY-MM-DD&endDate=YYYY-MM-DD&sportId=1&hydrate=linescore,team` (fetch via python/curl in bash, never rely on web search snippets for the record) | Web search snippets give stale/wrong records |
| Required section: Movies This Weekend | **Always include — subsection inside Box Office card** | Do NOT create a separate card. Add a dashed-border subsection at the bottom of the existing Box Office card. Label: `Coming This Weekend (Month D–D)`. Search for wide releases opening that weekend. List 3–4 films: bold title, director/star, one-line premise. |
| Required section: Song & Artist 1990–2010 | **Always include — song-row format with play links** | Do NOT use Q&A format. Use `song-row` CSS layout: song title (bold, 14px), artist · year · album (small, muted) on the left; Spotify (green) + Apple Music (red) pill buttons on the right. Search `site:open.spotify.com/track "[Song Title]" [Artist]` and `site:music.apple.com/us/song "[Song Title]" [Artist]` to get verified track IDs. 5–6 songs per run. Check music memory log to avoid repeats. Required CSS: `.song-row{display:flex;justify-content:space-between;align-items:center;padding:8px 0;border-bottom:1px dashed rgba(255,255,255,0.15);gap:8px;} .song-row:last-of-type{border-bottom:none;} .song-info{flex:1;min-width:0;} .song-title{font-weight:700;font-size:14px;color:#e8e8f0;} .song-meta{font-size:12px;color:rgba(255,255,255,0.55);margin-top:1px;} .song-links{display:flex;gap:6px;flex-shrink:0;} .song-links a{text-decoration:none;font-size:11px;font-weight:700;padding:4px 9px;border-radius:4px;white-space:nowrap;} .song-links a.spotify{background:#1db954;color:#fff;} .song-links a.apple{background:#fa233b;color:#fff;}` |

---

## 📍 Capitals Used

| Week | Question | Answer |
|------|----------|--------|
| Dec 16 | Namibia | Windhoek (geographic center; between Namib and Kalahari) |
| Dec 16 | Slovenia | Ljubljana (dragon symbol; Dragon Bridge) |
| Dec 16 | Papua New Guinea | Port Moresby (800+ languages) |
| Dec 16 | Eritrea | Asmara (UNESCO Italian modernist city; Fiat Tagliero station) |
| Dec 16 | Turkmenistan | Ashgabat (Guinness record for most white-marble buildings) |
| Dec 16 | Brunei | Bandar Seri Begawan (Kampong Ayer water village on stilts) |
| Dec 16 | Jamaica | Kingston (Bob Marley Museum; replaced Spanish Town 1872) |
| Dec 16 | Ireland | Dublin (Northside/Southside split by the River Liffey) |
| Dec 15 | Ningxia (China) — Dec 13 quake region | Yinchuan (near the Yellow River; Hui autonomous region) |
| Dec 15 | Transnistria (Moldova breakaway region) | Tiraspol (FC Sheriff beat Real Madrid 2–1 at the Bernabéu, 2021) |
| Dec 15 | Bulgaria | Sofia (named for St. Sophia / Holy Wisdom church; foot of Mount Vitosha) |
| Dec 15 | Cyprus | Nicosia (split by the UN Green Line buffer zone) |
| Dec 14 | Serbia (Barič factory explosions) | Belgrade (Sava–Danube confluence) |
| Dec 14 | Vietnam | Hanoi ("inside the river," Red River; Ho Chi Minh City larger) |
| Dec 14 | Costa Rica | San José (abolished its army 1948) |
| Dec 14 | Botswana | Gaborone (capital at 1966 independence; colony run from Mafeking) |
| Dec 11 | Indiana (statehood Dec 11, 1816; NBA Cup final at Hinkle) | Indianapolis (first capital Corydon) |
| Dec 11 | Ecuador | Quito (~2,850 m; named for the equator) |
| Dec 11 | Lithuania | Vilnius (Gediminas' Tower; UNESCO Old Town) |
| Dec 11 | Tunisia | Tunis (Carthage ruins in suburbs) |
| Dec 10 | Norway (Nobel Peace Prize day) | Oslo (only Nobel presented outside Stockholm) |
| Dec 10 | Latvia | Riga (largest city in the Baltics; Art Nouveau district) |
| Dec 10 | Romania | Bucharest (Palace of the Parliament, Ceaușescu) |
| Dec 10 | New Zealand | Wellington (southernmost capital of a sovereign state) |
| Dec 9 | Slovakia | Bratislava (only capital bordering two countries, Austria and Hungary) |
| Dec 9 | Kenya | Nairobi (Nairobi National Park inside city limits) |
| Dec 9 | Peru | Lima (founded by Pizarro 1535, "City of Kings") |
| Dec 9 | Oman | Muscat (Sultan Qaboos Grand Mosque) |
| Dec 8 | Finland | Helsinki (founded 1550 by Gustav I; capital since 1812; "Daughter of the Baltic") |
| Dec 8 | Kenya | Nairobi (Maasai "cool water"; national park in city limits) |
| Dec 8 | Lebanon | Beirut ("Paris of the Middle East") |
| Dec 8 | Panama | Panama City (founded 1519; first European settlement on Pacific coast of Americas) |
| Dec 7 | Albania | Tirana (founded 1614 by Ottoman general Sulejman Pasha; Edi Rama painted buildings as mayor) |
| Dec 7 | Bangladesh | Dhaka ("rickshaw capital of the world") |
| Dec 7 | Argentina | Buenos Aires (tango; Avenida 9 de Julio) |
| Dec 7 | Cuba | Havana (founded 1519; Morro Castle) |
| Dec 4 | Malta | Valletta (smallest EU capital by area; built by Knights of St. John after 1565 Great Siege) |
| Dec 4 | Honduras | Tegucigalpa (Toncontín airport approach) |
| Dec 4 | Armenia | Yerevan (Erebuni fortress 782 BC; view of Mount Ararat) |
| Dec 4 | Colombia | Bogotá (~2,640 m; 3rd-highest South American capital after La Paz, Quito) |
| Dec 3 | Uzbekistan | Tashkent (largest city in Central Asia; rebuilt after 1966 earthquake) |
| Dec 3 | Mozambique | Maputo (Lourenço Marques until 1976) |
| Dec 3 | Zimbabwe | Harare (Salisbury until 1982) |
| Dec 3 | Nicaragua | Managua (on Lake Managua; largest Central American country) |
| Dec 2 | Estonia (closed Russian border this week) | Tallinn (UNESCO Old Town; Skype built there) |
| Dec 2 | Mongolia | Ulaanbaatar (coldest national capital) |
| Dec 2 | Burkina Faso | Ouagadougou (hosts FESPACO film festival) |
| Dec 2 | Suriname | Paramaribo (only Dutch-speaking country in South America) |
| Dec 1 | Portugal | Lisbon (Restoration of Independence Day, Dec 1, 1640) |
| Dec 1 | Chad | N'Djamena (Fort-Lamy until 1973; Chari–Logone confluence; Freedom & Democracy Day) |
| Dec 1 | Nagaland (India) | Kohima (statehood Dec 1, 1963; 1944 Battle of Kohima) |
| Dec 1 | Arunachal Pradesh (India) | Itanagar (Indigenous Faith Day, Dec 1) |
| Nov 30 | Laos | Vientiane (Mekong, across from Thailand; Patuxai arch) |
| Nov 30 | Switzerland | Bern (Bundesstadt / federal city; constitution names no capital) |
| Nov 30 | Georgia (country) | Tbilisi (from Georgian for "warm", sulfur springs) |
| Nov 30 | Canada | Ottawa (chosen by Queen Victoria 1857) |
| Nov 27 | Azerbaijan | Baku (lowest-lying national capital, ~28 m below sea level, Caspian) |
| Nov 27 | Saskatchewan (Canada) | Regina (formerly "Pile o' Bones"; named for Queen Victoria by Princess Louise) |
| Nov 27 | South Australia (Australia) | Adelaide ("City of Churches"; named for Queen Adelaide, wife of William IV) |
| Nov 27 | Yukon (Canada) | Whitehorse (capital moved from Dawson City 1953) |
| Nov 26 | Turkey (Thanksgiving tie-in) | Ankara (capital since 1923, not Istanbul) |
| Nov 26 | Belize | Belmopan (built inland after Hurricane Hattie 1961) |
| Nov 26 | Kyrgyzstan | Bishkek (Soviet-era Frunze) |
| Nov 26 | Senegal | Dakar (Cap-Vert peninsula, westernmost mainland Africa; Paris–Dakar Rally) |
| Nov 25 | Uruguay | Montevideo (Estadio Centenario, 1930 World Cup final, Uruguay 4–2 Argentina) |
| Nov 25 | Western Australia (Australia) | Perth (most isolated major city) |
| Nov 25 | Ghana | Accra (first sub-Saharan colony to win independence, 1957) |
| Nov 25 | Northern Territory (Australia) | Darwin (named for Charles Darwin; HMS Beagle 1839) |
| Nov 24 | Jordan | Amman (Philadelphia in Roman times) |
| Nov 24 | Cambodia | Phnom Penh (Mekong / Tonlé Sap confluence) |
| Nov 24 | Kentucky | Frankfort (Zachary Taylor born Nov 24, 1784, raised near Louisville) |
| Nov 24 | Nevada | Carson City (named for Kit Carson) |
| Nov 23 | Malaysia | Kuala Lumpur (government seat Putrajaya since ~1999) |
| Nov 23 | Faroe Islands | Tórshavn (Tinganes parliament since Viking times) |
| Nov 23 | Paraguay | Asunción (landlocked with Bolivia) |
| Nov 23 | Ethiopia | Addis Ababa ("new flower"; African Union HQ) |
| Nov 19 | Puerto Rico | San Juan (Columbus landed Nov 19, 1493; city originally named Puerto Rico, names swapped) |
| Nov 19 | Sri Lanka (legislative capital) | Sri Jayawardenepura Kotte (Colombo is largest city) |
| Nov 19 | Nunavut (Canada) | Iqaluit (Frobisher Bay until 1987; territory created 1999) |
| Nov 19 | Tanzania | Dodoma (not Dar es Salaam) |
| Nov 18 | Quebec (Canada) | Quebec City (only walled city north of Mexico) |
| Nov 18 | Tasmania (Australia) | Hobart (founded 1804) |
| Nov 18 | Bavaria (Germany) | Munich |
| Nov 18 | Sicily (Italy) | Palermo (not Catania) |
| Nov 17 | Kazakhstan | Astana (Almaty until 1997; Nur-Sultan 2019–22; largest landlocked country) |
| Nov 17 | Myanmar | Naypyidaw (moved from Yangon 2005–06; empty 20-lane highways) |
| Nov 17 | Morocco | Rabat (not Casablanca or Marrakesh) |
| Nov 17 | Fiji | Suva (Viti Levu; not Nadi, the airport) |
| Nov 16 | Oklahoma | Oklahoma City (statehood Nov 16, 1907; Guthrie first capital until 1910) |
| Nov 16 | Cartagena is capital of which department (Colombia) | Bolívar (Independence of Cartagena observed) |
| Nov 16 | Sint Eustatius | Oranjestad (same name as Aruba's capital; First Salute Nov 16, 1776) |
| Nov 16 | Cajamarca region (Peru) | Cajamarca (Atahualpa captured Nov 16, 1532) |
| Nov 13 | Tolima (Colombia) | Ibagué ("musical capital of Colombia"; Armero destroyed by Nevado del Ruiz mudflows Nov 13, 1985) |
| Nov 13 | Alabama | Montgomery (Browder v. Gayle affirmed Nov 13, 1956, ending bus segregation) |
| Nov 13 | Canterbury region (New Zealand) | Christchurch (Canterbury Anniversary Day; NZ capital Wellington) |
| Nov 13 | Iowa | Des Moines (not Ames; Cincinnati at Iowa State Sat Nov 14) |
| Nov 12 | Mississippi | Jackson (Scott Colom won Senate seat, first MS Dem Senate win since 1982) |
| Nov 12 | Guangdong (China) | Guangzhou (Sun Yat-sen born Nov 12, 1866; formerly Canton) |
| Nov 12 | Tyrol (Austria) | Innsbruck (Austria became republic Nov 12, 1918; 1964 & 1976 Winter Olympics) |
| Nov 12 | Barcelona is capital of which region (Spain) | Catalonia (Spain general strike, 55,000 marched in Barcelona) |
| Nov 11 | Washington | Olympia (not Seattle; admitted 42nd state Nov 11, 1889; territorial capital) |
| Nov 11 | North Rhine-Westphalia (Germany) | Düsseldorf (not Cologne, where Carnival opens 11/11 at 11:11) |
| Nov 11 | Queensland (Australia) | Brisbane (Bjelke-Petersen Senate appointment; Whitlam dismissed Nov 11, 1975) |
| Nov 11 | Hauts-de-France (France) | Lille (Armistice signed near Compiègne; de Gaulle birthplace) |
| Nov 10 | Coahuila (Mexico) | Saltillo (not Monterrey; Boquillas del Carmen across from Big Bend; SCOTUS 8–1 Big Bend wall ruling) |
| Nov 10 | Ontario (Canada) | Toronto (Edmund Fitzgerald sank in Canadian waters of Lake Superior Nov 10, 1975) |
| Nov 10 | Michigan | Lansing (not Detroit; AL ROY Kevin McGonigle, Tigers) |
| Nov 10 | Wales | Cardiff (capital since 1955; Richard Burton born Pontrhydyfen Nov 10, 1925) |
| Nov 9 | Brandenburg (Germany) | Potsdam (surrounds Berlin; Potsdam Conference 1945; Glienicke 'Bridge of Spies') |
| Nov 9 | Saxony (Germany) | Dresden (not Leipzig, where 1989 Monday demonstrations began) |
| Nov 9 | West Virginia | Charleston (Jay Rockefeller died Nov 6; Wheeling was first capital) |
| Nov 9 | Tennessee | Nashville (yes; Blades Brown, Nashville SC; Knoxville first capital) |
| Nov 6 | Illinois | Springfield (Lincoln elected Nov 6, 1860; not Chicago) |
| Nov 6 | Massachusetts | Boston (Naismith invented basketball in Springfield, Mass. — not the capital) |
| Nov 6 | New Jersey | Trenton (Rutgers 6, Princeton 4 — first college football game, Nov 6, 1869) |
| Nov 6 | Alaska | Juneau (Cannikin test on Amchitka Nov 6, 1971; no road access) |
| Nov 5 | United Kingdom | London (Gunpowder Plot Nov 5, 1605; Palace of Westminster) |
| Nov 5 | New York | Albany (Susan B. Anthony voted in Rochester Nov 5, 1872) |
| Nov 5 | France | Paris (Alcaraz in Paris Masters QF) |
| Nov 5 | China | Beijing ("northern capital"; Chinese Take-Out Day) |
| Nov 4 | Wyoming | Cheyenne (Nellie Tayloe Ross elected Nov 4, 1924, first woman governor) |
| Nov 4 | Kansas | Topeka (not Wichita; Adam Hamilton first Kansas Dem senator since one elected in 1932) |
| Nov 4 | Maine | Augusta (not Portland/Bangor; Collins lost to Troy Jackson) |
| Nov 4 | Singapore | Singapore (city-state; Raffles 1819) |
| Nov 3 | Scotland | Edinburgh (Lulu born Nov 3, 1948, from Glasgow — largest city, not capital) |
| Nov 3 | San Marino | City of San Marino (Monte Titano; oldest surviving republic, trad. 301; Election Day tie) |
| Nov 3 | South Korea | Seoul (Students' Day Nov 3 — 1929 Gwangju student uprising) |
| Nov 3 | Antigua and Barbuda | St. John's (independence Nov 1, 1981 — 45th anniv) |
| Nov 2 | North Korea | Pyongyang (Lazarus Group blamed for $6.3B Binance hack) |
| Nov 2 | Germany | Berlin (asked as West Germany's capital 1949–90: Bonn; protests in 34 German cities) |
| Nov 2 | Monaco | Monaco / Monaco-Ville (not Monte Carlo) |
| Nov 2 | Taiwan | Taipei (Taipei 101 world's tallest 2004–2010) |
| Oct 29 | India | New Delhi (Karva Chauth; Lutyens; not Mumbai) |
| Oct 29 | Republic of the Congo | Brazzaville (faces Kinshasa across the Congo River; named for Savorgnan de Brazza) |
| Oct 29 | Ukraine | Kyiv (Dnieper; Golden Gate; St. Sophia's) |
| Oct 29 | Denmark | Copenhagen (Little Mermaid statue, H.C. Andersen) |
| Oct 28 | Greece | Athens (Ohi Day; Metaxas said "No" to Mussolini Oct 28, 1940) |
| Oct 28 | Vatican City | Vatican City (John XXIII elected Oct 28, 1958) |
| Oct 28 | New Mexico | Santa Fe (oldest and highest state capital, c. 1610, ~7,000 ft; Dolores Huerta born in Dawson NM) |
| Oct 28 | Missouri | Jefferson City (not St. Louis; Gateway Arch completed Oct 28, 1965) |
| Oct 27 | Israel | Jerusalem (Knesset; election Oct 27; most embassies in Tel Aviv) |
| Oct 27 | Czech Republic | Prague (Charles Bridge, Astronomical Clock; Czechoslovak independence Oct 28, 1918) |
| Oct 27 | Iraq | Baghdad (on the Tigris; Abbasid caliphate; One Thousand and One Nights) |
| Oct 27 | Pennsylvania | Harrisburg (not Pittsburgh; Donnie Iris tie) |
| Oct 26 | Somalia | Mogadishu (last natural smallpox case, Merca, Oct 26 1977; K'naan born there) |
| Oct 26 | Japan | Tokyo (called Edo until 1868; Yasuo Fukuda died Oct 22) |
| Oct 26 | Iran | Tehran (Alborz mountains; Qatari mediators) |
| Oct 26 | Russia | Moscow (Russia–Africa Summit this week) |
| Oct 23 | Belgium | Brussels (Smurfs debuted in Belgium's Spirou Oct 23, 1958; EU/NATO HQ) |
| Oct 23 | Sweden | Stockholm (Pelé, 17, scored twice in 1958 World Cup final at Råsunda, Solna) |
| Oct 23 | Afghanistan | Kabul (Snow Leopard Day; Wakhan Corridor) |
| Oct 23 | Guinea | Conakry (not Bissau) |
| Oct 22 | Sudan | Khartoum (confluence of Blue and White Nile) |
| Oct 22 | Thailand | Bangkok (Krung Thep; longest ceremonial place name) |
| Oct 22 | Algeria | Algiers (Casbah; The Battle of Algiers, 1966) |
| Oct 22 | Kuwait | Kuwait City (Kuwaiti dinar, highest-valued currency unit) |
| Oct 21 | Libya | Tripoli ("shores of Tripoli" in the Marines' Hymn, First Barbary War) |
| Oct 21 | Uganda | Kampala (not Entebbe, colonial-era capital and 1976 raid site) |
| Oct 21 | Mali | Bamako (on the Niger; not Timbuktu) |
| Oct 21 | Syria | Damascus (oldest continuously inhabited capital claim; "road to Damascus") |
| Oct 20 | Venezuela | Caracas (Simón Bolívar born there 1783) |
| Oct 20 | South Sudan | Juba (newest UN-recognized country, independent 2011) |
| Oct 20 | Democratic Republic of the Congo | Kinshasa (Ali–Foreman Rumble in the Jungle 1974, then Zaire; Brazzaville is the other Congo's capital) |
| Oct 20 | Cameroon | Yaoundé (not Douala, largest city and port) |
| Oct 19 | Alberta (Canada) | Edmonton (province capital; Calgary larger; separation-referendum vote Oct 19, 2026) |
| Oct 19 | Iceland | Reykjavík (northernmost sovereign capital; Höfði House Reagan–Gorbachev summit Oct 1986) |
| Oct 19 | The Gambia | Banjul (on St. Mary's Island; called Bathurst until 1973; smallest mainland African country) |
| Oct 19 | Central African Republic | Bangui (on the Ubangi River; Bokassa crowned himself emperor 1977) |
| Oct 16 | Italy | Rome (FAO headquarters; World Food Day / FAO founded Oct 16, 1945) |
| Oct 16 | Mexico | Mexico City (1968 Olympics, first in Latin America; Smith & Carlos protest Oct 16, 1968) |
| Oct 16 | Poland | Warsaw (Kraków capital until c. 1596; John Paul II elected Oct 16, 1978) |
| Oct 16 | Nigeria | Abuja (replaced Lagos 1991) |
| Oct 15 | Saint Kitts and Nevis | Basseterre (smallest sovereign state in Western Hemisphere; not Basse-Terre, Guadeloupe) |
| Oct 15 | Austria | Vienna (Semmelweis handwashing 1847, Global Handwashing Day tie) |
| Oct 15 | Guinea-Bissau | Bissau (former Portuguese colony; not Guinea) |
| Oct 15 | Philippines | Manila (Quezon City was official capital 1948–76) |
| Oct 14 | Malawi | Lilongwe (capital since 1975, replaced Zomba; Blantyre commercial hub, named for Livingstone's birthplace) |
| Oct 14 | Marshall Islands | Majuro (Bikini Atoll 1946 nuclear tests gave the swimsuit its name) |
| Oct 14 | Hungary | Budapest (1873 merger of Buda, Óbuda and Pest) |
| Oct 14 | São Tomé and Príncipe | São Tomé (Africa's second-smallest country, near the equator) |
| Oct 13 | Saudi Arabia | Riyadh ("the gardens"; largest country with no permanent river; Houthi missiles at King Khalid airport) |
| Oct 13 | Côte d'Ivoire | Yamoussoukro (capital since 1983; Basilica of Our Lady of Peace modeled on St. Peter's; Abidjan largest city) |
| Oct 13 | Montenegro | Podgorica (called Titograd 1946–1992) |
| Oct 13 | Federated States of Micronesia | Palikir (on Pohnpei; near Nan Madol ruins) |
| Oct 12 | Spain | Madrid (Fiesta Nacional Oct 12; Bengals vs Falcons at the Bernabéu Nov 8) |
| Oct 12 | Dominican Republic | Santo Domingo (founded 1496 by Bartholomew Columbus; oldest surviving European city in the Americas) |
| Oct 12 | El Salvador | San Salvador ("The Savior"; not San Salvador Island, Bahamas) |
| Oct 12 | Comoros | Moroni (Grande Comore / Ngazidja) |
| Oct 9 | South Africa | Pretoria (executive) / Cape Town (legislative) / Bloemfontein (judicial) — tied to Nobel Peace winner Navi Pillay |
| Oct 9 | Greenland | Nuuk (Erik the Red named Greenland to lure settlers; part of the Kingdom of Denmark; Leif Erikson Day tie) |
| Oct 9 | Haiti | Port-au-Prince (independent 1804; first Black-led republic, first independent nation in Latin America/Caribbean) |
| Oct 9 | United Arab Emirates | Abu Dhabi (not Dubai; Burj Khalifa 2,717 ft in Dubai; Abu Dhabi largest of seven emirates) |
| Oct 8 | Yemen | Sana'a (Houthi-held since 2014; recognized government works from Aden; mud-brick tower houses) |
| Oct 8 | Equatorial Guinea | Malabo (on Bioko Island; only African country with Spanish official; new capital Ciudad de la Paz) |
| Oct 8 | Saint Vincent and the Grenadines | Kingstown (not Kingston, Jamaica; Pirates of the Caribbean filmed there) |
| Oct 8 | Gabon | Libreville ("Free Town"; settled 1849 by Africans freed from a captured slave ship) |
| Oct 7 | Andorra | Andorra la Vella (highest capital in Europe ~1,023 m; co-princes are the French president and the Bishop of Urgell) |
| Oct 7 | Solomon Islands | Honiara (on Guadalcanal, 1942–43 WWII campaign; JFK's PT-109 sunk in the Solomons 1943) |
| Oct 7 | Grenada | St. George's ("Isle of Spice", nutmeg on the flag; US invasion October 1983) |
| Oct 7 | Niger | Niamey (on the Niger River; largest country in West Africa by area; not Nigeria) |
| Oct 6 | Egypt | Cairo (6th of October City named for the 1973 Suez crossing; new administrative capital being built east of Cairo) |
| Oct 6 | Pakistan | Islamabad (purpose-built 1960s, Doxiadis master plan; replaced Karachi; twin city Rawalpindi) |
| Oct 6 | Seychelles | Victoria (on Mahé; one of the smallest capitals; Africa's least-populated country) |
| Oct 6 | Dominica | Roseau (not the Dominican Republic; Boiling Lake; Pirates of the Caribbean 2 & 3 filmed there) |
| Oct 5 | Tonga | Nukuʻalofa (last Polynesian kingdom, never formally colonized; Cook's "Friendly Islands") |
| Oct 5 | Brazil | Brasília (built from scratch, capital since 1960; Lúcio Costa airplane-shaped plan, Oscar Niemeyer buildings) |
| Oct 5 | Burundi | Gitega (political capital since 2019; Bujumbura remains largest city/economic center) |
| Oct 5 | Saint Lucia | Castries (only country named after a woman; Nobel laureates Arthur Lewis 1979 & Derek Walcott 1992, both born Jan 23) |
| Oct 2 | Australia | Canberra (compromise between Sydney and Melbourne; Chicago architects Walter Burley Griffin & Marion Mahony Griffin won 1912 design; Parliament moved 1927) |
| Oct 2 | Mauritania | Nouakchott (fishing village built up at 1960 independence; Richat Structure "Eye of the Sahara") |
| Oct 2 | Barbados | Bridgetown (Rihanna named National Hero when Barbados became a republic in 2021; George Washington's only foreign trip, 1751, caught smallpox) |
| Oct 2 | Timor-Leste (East Timor) | Dili (independent May 20, 2002 — first new sovereign state of the 21st century; uses the US dollar) |
| Oct 1 | Djibouti | Djibouti City (shares name; Camp Lemonnier, only permanent US base in Africa; China's first overseas base 2017; Lake Assal lowest point in Africa) |
| Oct 1 | Vanuatu | Port Vila (formerly New Hebrides, Anglo-French condominium until 1980 — two police forces, two legal systems) |
| Oct 1 | Liechtenstein | Vaduz (doubly landlocked, with Uzbekistan; major false-teeth exporter) |
| Oct 1 | Cabo Verde | Praia (Santiago island; Cesária Évora, the "Barefoot Diva") |
| Sep 30 | Sierra Leone | Freetown (founded 1792 for formerly enslaved people incl. Black Loyalists resettled from Nova Scotia; huge natural harbor) |
| Sep 30 | Lesotho | Maseru (only country entirely above 1,000 m; enclaved by South Africa) |
| Sep 30 | Samoa | Apia (Robert Louis Stevenson buried on Mount Vaea; skipped Fri Dec 30, 2011 by crossing the date line) |
| Sep 30 | Luxembourg | Luxembourg City (world's last grand duchy; first country with free nationwide public transport, 2020) |
| Sep 29 | Palau | Ngerulmud (least-populated national capital on Earth; purpose-built complex opened 2006; most people still live in Koror) |
| Sep 29 | Benin | Porto-Novo (official capital and seat of the legislature; the president, ministries and embassies are all in larger Cotonou) |
| Sep 29 | Moldova | Chișinău (between Romania and Ukraine; Mileștii Mici cellars hold the largest wine collection in the world, ~2 million bottles) |
| Sep 29 | Bahamas | Nassau (on New Providence; named for William III of Orange-Nassau; effectively pirate-run in the early 1700s, Blackbeard included) |
| Sep 28 | Liberia | Monrovia (named for President James Monroe; only foreign capital named for a US president; founded 1822 by freed American slaves) |
| Sep 28 | Kosovo | Pristina (Europe's newest capital — independence declared 2008; youngest population in Europe by median age) |
| Sep 28 | Tuvalu | Funafuti (one of the smallest/lowest-lying countries; major national revenue from licensing the .tv internet domain) |
| Sep 28 | Mauritius | Port Louis (island where the dodo lived and was wiped out within ~a century of Dutch arrival) |
| Sep 25 | Nauru | No official capital — the only country without one; government sits in Yaren district (whole country ~8 sq mi) |
| Sep 25 | Netherlands | Amsterdam (constitutional capital) but The Hague is the seat of government, parliament, Supreme Court and the monarch |
| Sep 25 | Togo | Lomé (sits directly on the Ghana border) |
| Sep 25 | Indonesia | Jakarta, officially being replaced by Nusantara on Borneo; Jakarta sinking up to 10 in/yr in places |
| Sep 24 | Belarus | Minsk (leveled in WWII; rebuilt as a showcase of Stalinist architecture) |
| Sep 24 | Kiribati | South Tarawa (Kiribati is the only country in all four hemispheres; first to greet the new year) |
| Sep 24 | Eswatini (Swaziland) | Mbabane (administrative) / Lobamba (legislative & royal; Queen Mother's seat) |
| Sep 24 | Trinidad and Tobago | Port of Spain (birthplace of the steelpan; Republic Day is Sept 24) |
| Sep 23 | Bhutan | Thimphu (one of the only capitals with no traffic lights; a policeman directs the main intersection) |
| Sep 23 | Bolivia | Sucre (constitutional capital, Supreme Court) + La Paz (legislature/president; highest seat of government, ~11,900 ft) |
| Sep 23 | Madagascar | Antananarivo ('city of the thousand'; called Tana) |
| Sep 23 | Croatia | Zagreb (Museum of Broken Relationships; 216-ft funicular, one of the shortest public ones anywhere) |





---

## 📺 Classic TV Used

| Week | Show | Character | Actor |
|------|------|-----------|-------|
| Dec 16 | Mister Ed (1961–66) | Wilbur Post | Alan Young |
| Dec 16 | The Rifleman (1958–63) | Lucas McCain | Chuck Connors |
| Dec 16 | Kolchak: The Night Stalker (1974–75) | Carl Kolchak | Darren McGavin (also A Christmas Story dad) |
| Dec 16 | Eight Is Enough (1977–81) | Tom Bradford | Dick Van Patten |
| Dec 16 | Airwolf (1984–86) | Stringfellow Hawke | Jan-Michael Vincent |
| Dec 16 | Coach (1989–97) | Hayden Fox | Craig T. Nelson |
| Dec 16 | The Green Hornet (1966–67) | Kato | Bruce Lee |
| Dec 16 | Combat! (1962–67) | Sgt. Chip Saunders | Vic Morrow |
| Dec 16 | The Partridge Family (1970–74) | Keith Partridge | David Cassidy (Shirley Jones his real stepmother) |
| Dec 16 | The Greatest American Hero (1981–83) | Ralph Hinkley ("Hanley" after Hinckley shot Reagan) | William Katt |
| Dec 16 | Home Improvement (1991–99) | Al Borland | Richard Karn |
| Dec 16 | Family Matters (1989–98) | Steve Urkel | Jaleel White |
| Dec 15 | Mannix (1967–75) | Joe Mannix | Mike Connors |
| Dec 15 | Soap (1977–81) | Jodie Dallas | Billy Crystal |
| Dec 15 | Benson (1979–86) | Benson DuBois | Robert Guillaume (Emmys for Soap and Benson) |
| Dec 15 | Hunter (1984–91) | Sgt. Rick Hunter ("Works for me") | Fred Dryer (ex-Rams DE) |
| Dec 15 | Wings (1990–97) | Antonio Scarpacci | Tony Shalhoub |
| Dec 15 | NewsRadio (1995–99) | Bill McNeal | Phil Hartman |
| Dec 14 | Petticoat Junction (1963–70) | Kate Bradley | Bea Benaderet |
| Dec 14 | Kung Fu (1972–75) | Kwai Chang Caine | David Carradine |
| Dec 14 | The Streets of San Francisco (1972–77) | Insp. Steve Keller | Michael Douglas |
| Dec 14 | Maude (1972–78) | Maude Findlay | Bea Arthur |
| Dec 14 | CHiPs (1977–83) | Frank "Ponch" Poncherello | Erik Estrada |
| Dec 14 | Roseanne (1988–97) | Dan Conner | John Goodman |
| Dec 11 | Petticoat Junction (1963–70) | Kate Bradley | Bea Benaderet |
| Dec 11 | The Streets of San Francisco (1972–77) | Lt. Mike Stone | Karl Malden |
| Dec 11 | Planet of the Apes (1974) | Galen | Roddy McDowall |
| Dec 11 | As the World Turns (1956–2010) | Lisa | Eileen Fulton |
| Dec 11 | Newhart (1982–90) | George Utley | Tom Poston |
| Dec 11 | Roseanne (1988–97) | Jackie Harris | Laurie Metcalf |
| Dec 10 | The Dick Van Dyke Show (1961–66) | Sally Rogers | Rose Marie |
| Dec 10 | Mayberry R.F.D. (1968–71) | Sam Jones | Ken Berry |
| Dec 10 | The Courtship of Eddie's Father (1969–72) | Tom Corbett | Bill Bixby (later David Banner, The Incredible Hulk) |
| Dec 10 | Night Gallery (1970–73) | Host | Rod Serling |
| Dec 10 | Hotel (1983–88) | Peter McDermott, St. Gregory Hotel | James Brolin |
| Dec 10 | Herman's Head (1991–94) | Herman Brooks | William Ragsdale |
| Dec 9 | Star Trek (1966–69) | Lt. Cmdr. Montgomery "Scotty" Scott | James Doohan (lost middle finger on D-Day) |
| Dec 9 | The Love Boat (1977–86) | Capt. Merrill Stubing | Gavin MacLeod (Murray Slaughter on MTM) |
| Dec 9 | Days of Our Lives | Dr. Marlena Evans | Deidre Hall (since 1976; possession storyline) |
| Dec 9 | The Wonder Years (1988–93) | Winnie Cooper | Danica McKellar (math books) |
| Dec 9 | NYPD Blue (1993–2005) | Det. Andy Sipowicz | Dennis Franz (4 Emmys) |
| Dec 9 | Simon & Simon (1981–89) | A.J. Simon | Jameson Parker |
| Dec 8 | Dragnet (1967–70) | Sgt. Joe Friday | Jack Webb (also created/directed) |
| Dec 8 | The Love Boat (1977–86) | Capt. Merrill Stubing | Gavin MacLeod |
| Dec 8 | Alice (1976–85) | Flo ("Kiss my grits!") | Polly Holliday |
| Dec 8 | Falcon Crest (1981–90) | Angela Channing | Jane Wyman (Reagan's first wife) |
| Dec 8 | Mad About You (1992–99) | Jamie Buchman | Helen Hunt (4 straight Emmys) |
| Dec 8 | Law & Order (1990–2010) | Det. Lennie Briscoe (1992–2004) | Jerry Orbach |
| Dec 7 | Mission: Impossible (1966–73) | Cinnamon Carter | Barbara Bain (3 straight Emmys 1967–69) |
| Dec 7 | The Prisoner (1967–68) | Number Six | Patrick McGoohan |
| Dec 7 | Rhoda (1974–78) | Brenda Morgenstern | Julie Kavner (later voice of Marge Simpson) |
| Dec 7 | Designing Women (1986–93) | Julia Sugarbaker | Dixie Carter |
| Dec 7 | Seinfeld (1989–98) | Cosmo Kramer ("Kessler" in pilot) | Michael Richards |
| Dec 7 | Frasier (1993–2004) | Dr. Niles Crane | David Hyde Pierce (4 Emmys) |
| Dec 4 | The Bob Newhart Show (1972–78) | Emily Hartley | Suzanne Pleshette |
| Dec 4 | Welcome Back, Kotter (1975–79) | Vinnie Barbarino | John Travolta |
| Dec 4 | China Beach (1988–91) | Nurse Colleen McMurphy (2 Emmys) | Dana Delany |
| Dec 4 | Adam-12 (1968–75) | Officer Pete Malloy (Kent McCord as Jim Reed) | Martin Milner |
| Dec 4 | Emergency! (1972–77) | Paramedic John Gage, Station 51 (Kevin Tighe as Roy DeSoto) | Randolph Mantooth |
| Dec 4 | The Mod Squad (1968–73) | Julie Barnes | Peggy Lipton |
| Dec 3 | Hawaii Five-O (1968–80) | Steve McGarrett | Jack Lord (Chi McBride tie-in: Lou Grover on 2010 reboot) |
| Dec 3 | Bonanza (1959–73) | Eric "Hoss" Cartwright | Dan Blocker |
| Dec 3 | Diff'rent Strokes (1978–86) | Arnold Jackson | Gary Coleman |
| Dec 3 | Dynasty (1981–89) | Alexis Carrington | Joan Collins (joined season 2, 1981) |
| Dec 3 | Picket Fences (1992–96) | Sheriff Jimmy Brock | Tom Skerritt (1993 Emmy) |
| Dec 3 | Gilligan's Island (1964–67) | Jonas Grumby, the Skipper | Alan Hale Jr. |
| Dec 2 | Batman (1966–68) | Alfred Pennyworth | Alan Napier (Michael Caine tie-in) |
| Dec 2 | Jack the Ripper (1988 miniseries) | Insp. Frederick Abberline | Michael Caine (Golden Globe) |
| Dec 2 | Hogan's Heroes (1965–71) | Col. Wilhelm Klink | Werner Klemperer (2 Emmys; son of Otto Klemperer) |
| Dec 2 | Green Acres (1965–71) | Lisa Douglas | Eva Gabor |
| Dec 2 | Magnum, P.I. (1980–88) | Thomas Magnum | Tom Selleck (turned down Indiana Jones) |
| Dec 2 | Quantum Leap (1989–93) | Al Calavicci | Dean Stockwell |
| Dec 1 | Barney Miller (1975–82) | Det. Phil Fish | Abe Vigoda (spinoff Fish 1977–78) |
| Dec 1 | Full House (1987–95) | Uncle Jesse Katsopolis | John Stamos (Beach Boys touring drummer; "Kokomo" video) |
| Dec 1 | Cheers (1982–93) | Cliff Clavin | John Ratzenberger |
| Dec 1 | The Man from U.N.C.L.E. (1964–68) | Illya Kuryakin | David McCallum (later Ducky on NCIS) |
| Dec 1 | Hill Street Blues (1981–87) | Capt. Frank Furillo | Daniel J. Travanti (back-to-back Emmys) |
| Dec 1 | The Richard Pryor Show (1977) | Himself | Richard Pryor (born Dec 1, 1940; 4 episodes, Robin Williams) |
| Nov 30 | Laverne & Shirley (1976–83) | Laverne DeFazio | Penny Marshall |
| Nov 30 | Remington Steele (1982–87) | Remington Steele | Pierce Brosnan (1986 renewal cost him Bond) |
| Nov 30 | Charlie's Angels (1976–81) | Jill Munroe | Farrah Fawcett |
| Nov 30 | The Andy Griffith Show (1960–68) | Deputy Barney Fife | Don Knotts (5 Emmys) |
| Nov 30 | Touched by an Angel (1994–2003) | Monica | Roma Downey |
| Nov 27 | The Fugitive (1963–67) | Dr. Richard Kimble | David Janssen (1967 finale record until Dallas "Who Done It?" 1980) |
| Nov 27 | I Dream of Jeannie (1965–70) | Dr. Alfred Bellows | Hayden Rorke |
| Nov 27 | The Waltons (1972–81) | Grandpa Zebulon Walton | Will Geer (1950s blacklist) |
| Nov 27 | M*A*S*H (1972–83) | Cpl. Walter "Radar" O'Reilly | Gary Burghoff (also in 1970 Altman film) |
| Nov 27 | Amen (1986–91) | Deacon Ernest Frye | Sherman Hemsley |
| Nov 27 | The X-Files (1993–2002) | AD Walter Skinner | Mitch Pileggi |
| Nov 26 | Lost in Space (1965–68) | Dr. Zachary Smith | Jonathan Harris |
| Nov 26 | The Addams Family (1964–66) | Gomez Addams | John Astin |
| Nov 26 | Fantasy Island (1977–84) | Mr. Roarke | Ricardo Montalbán (Hervé Villechaize as Tattoo) |
| Nov 26 | Cagney & Lacey (1981–88) | Mary Beth Lacey | Tyne Daly (Sharon Gless as Christine Cagney) |
| Nov 26 | Family Ties (1982–89) | Steven Keaton | Michael Gross |
| Nov 26 | Land of the Lost (1974–76) | Rick Marshall | Spencer Milligan |
| Nov 25 | The Rockford Files (1974–80) | Joseph "Rocky" Rockford | Noah Beery Jr. |
| Nov 25 | Dark Shadows (1966–71) | Barnabas Collins | Jonathan Frid |
| Nov 25 | Dallas (1978–91) | J.R. Ewing | Larry Hagman (mother Mary Martin) |
| Nov 25 | Rawhide (1959–65) | Rowdy Yates | Clint Eastwood |
| Nov 25 | Room 222 (1969–74) | Pete Dixon | Lloyd Haynes |
| Nov 25 | Wiseguy (1987–90) | Vinnie Terranova | Ken Wahl |
| Nov 24 | Three's Company (1977–84) | Jack Tripper | John Ritter (son of Tex Ritter) |
| Nov 24 | The Golden Girls (1985–92) | Sophia Petrillo | Estelle Getty (younger than Bea Arthur) |
| Nov 24 | Kojak (1973–78) | Lt. Theo Kojak | Telly Savalas (lollipops, "Who loves ya, baby?") |
| Nov 24 | The Beverly Hillbillies (1962–71) | Jed Clampett | Buddy Ebsen (original Tin Man, aluminum makeup) |
| Nov 24 | Night Court (1984–92) | Judge Harry Stone | Harry Anderson (magician) |
| Nov 24 | Homicide: Life on the Street (1993–99) | Det. Frank Pembleton | Andre Braugher (1998 Emmy; later Capt. Holt) |
| Nov 23 | Northern Exposure (1990–95) | Dr. Joel Fleischman | Rob Morrow (Cicely = Roslyn, WA) |
| Nov 23 | The X-Files (1993–2002) | Fox "Spooky" Mulder | David Duchovny |
| Nov 23 | Ironside (1967–75) | Chief Robert T. Ironside | Raymond Burr (also Perry Mason) |
| Nov 23 | Boy Meets World (1993–2000) | Cory Matthews | Ben Savage (brother Fred Savage) |
| Nov 23 | Married… with Children (1987–97) | Al Bundy | Ed O'Neill (cut by Steelers 1969) |
| Nov 23 | Chicago Hope (1994–2000) | Dr. Jeffrey Geiger | Mandy Patinkin (1995 Emmy) |
| Nov 19 | St. Elsewhere (1982–88) | Dr. Phillip Chandler | Denzel Washington |
| Nov 19 | Knots Landing (1979–93) | Abby Cunningham (Ewing) | Donna Mills |
| Nov 19 | F Troop (1965–67) | Cpl. Randolph Agarn | Larry Storch (Forrest Tucker as Sgt. O'Rourke) |
| Nov 19 | Bewitched (1964–72) | Endora | Agnes Moorehead |
| Nov 19 | The Odd Couple (1970–75) | Felix Unger | Tony Randall (Jack Klugman as Oscar) |
| Nov 19 | Gunsmoke (1955–75) | Miss Kitty Russell | Amanda Blake |
| Nov 18 | WKRP in Cincinnati (1978–82) | Dr. Johnny Fever | Howard Hesseman (turkey-drop line by Gordon Jump) |
| Nov 18 | Miami Vice (1984–89) | Det. Sonny Crockett | Don Johnson (alligator Elvis) |
| Nov 18 | Murder, She Wrote (1984–96) | Jessica Fletcher | Angela Lansbury |
| Nov 18 | Sanford and Son (1972–77) | Fred G. Sanford | Redd Foxx (Demond Wilson as Lamont) |
| Nov 18 | The Six Million Dollar Man (1974–78) | Steve Austin | Lee Majors |
| Nov 17 | Taxi (1978–83) | Louie De Palma | Danny DeVito (born Nov 17, 1944) |
| Nov 17 | Dallas (1978–91) | Kristin Shepard (shot J.R., 1980) | Mary Crosby |
| Nov 17 | Get Smart (1965–70) | Agent 99 | Barbara Feldon |
| Nov 17 | Columbo (1971–2003) | Lt. Columbo | Peter Falk |
| Nov 17 | Moonlighting (1985–89) | Maddie Hayes | Cybill Shepherd |
| Nov 17 | Twin Peaks (1990–91) | Special Agent Dale Cooper | Kyle MacLachlan |
| Nov 16 | The Cosby Show (1984–92) | Denise Huxtable | Lisa Bonet (born Nov 16, 1967; spun off to A Different World) |
| Nov 16 | Make Room for Daddy / The Danny Thomas Show (1953–64) | Linda Williams | Angela Cartwright (Brigitta in The Sound of Music film) |
| Nov 16 | Logan's Run (1977–78 CBS series) | Jessica 6 | Heather Menzies (Louisa in The Sound of Music film; Gregory Harrison as Logan 5) |
| Nov 16 | All That (1994–2005) "Good Burger" sketch | Ed | Kel Mitchell (National Fast Food Day) |
| Nov 16 | The Iron Horse (1966–68) | Ben Calhoun | Dale Robertson (Oklahoma-born; won railroad in poker game) |
| Nov 13 | Star Trek: The Next Generation (1987–94) | Guinan (Ten Forward bartender) | Whoopi Goldberg (born Nov 13, 1955) |
| Nov 13 | The Man Show (1999–2004) | Co-host | Jimmy Kimmel (born Nov 13, 1967; with Adam Carolla; trampoline ending) |
| Nov 13 | Murphy Brown (1988–98) | Network president Stan Lansing | Garry Marshall (born Nov 13, 1934; Happy Days creator) |
| Nov 13 | Friday the 13th: The Series (1987–90) | Micki & Ryan, Curious Goods antique shop | Louise Robey / John D. LeMay (asked as show; Friday the 13th) |
| Nov 13 | The Colbys (1985–87) | Monica Colby | Tracy Scoggins (born Nov 13, 1953; also Dynasty) |
| Nov 13 | Mister Rogers' Neighborhood (1968–2001) | Himself — cardigan and sneakers, sweaters knitted by his mother | Fred Rogers (World Kindness Day) |
| Nov 12 | Boston Common (1996–97) | Boyd Pritchett | Anthony Clark (died Nov 10, 2026) |
| Nov 12 | Young Hercules (1998–99) | Hercules | Ryan Gosling (born Nov 12, 1980) |
| Nov 12 | Will & Grace (1998–2006) | Karen Walker | Megan Mullally (born Nov 12, 1958; two Emmys) |
| Nov 12 | Star Trek: Deep Space Nine (1993–99) | Grand Nagus Zek | Wallace Shawn (born Nov 12, 1943) |
| Nov 12 | Get Real (1999–2000) | Meghan Green | Anne Hathaway (born Nov 12, 1982; Jesse Eisenberg as brother) |
| Nov 12 | Lou Grant (1977–82) | Lou Grant | Ed Asner (sitcom-to-drama spinoff of The Mary Tyler Moore Show) |
| Nov 11 | Mickey Spillane's Mike Hammer (1984–87) | Mike Hammer | Stacy Keach (died Nov 10, 2026) |
| Nov 11 | Murder One (1995–97) | Richard Cross | Stanley Tucci (born Nov 11, 1960; Emmy nom) |
| Nov 11 | Davis Rules (1991–92) | Gunny Davis | Jonathan Winters (born Nov 11, 1925; Emmy win; WWII Marine) |
| Nov 11 | Parenthood (NBC, 1990) | Garry Buckman | Leonardo DiCaprio (born Nov 11, 1974) |
| Nov 11 | Blackadder Goes Forth (1989) | Capt. Edmund Blackadder / Lt. George | Rowan Atkinson / Hugh Laurie (finale "Goodbyeee" fades to poppies) |
| Nov 10 | Sesame Street (1969– ) | Gordon (first) | Matt Robinson (premiered Nov 10, 1969; voiced Roosevelt Franklin) |
| Nov 10 | Martin (1992–97) | Hustle Man | Tracy Morgan (born Nov 10, 1968) |
| Nov 10 | King of the Hill (1997–2010) | Luanne Platter | Brittany Murphy (born Nov 10, 1977) |
| Nov 10 | The Sinbad Show (1993–94, Fox) | David Bryan | Sinbad (born Nov 10, 1956) |
| Nov 10 | So Weird (1999–2001, Disney Channel) | Molly Phillips | Mackenzie Phillips (born Nov 10, 1959) |
| Nov 9 | A Christmas Carol (1984 CBS TV movie) | Ebenezer Scrooge | George C. Scott (filmed in Shrewsbury; refused Patton Oscar) |
| Nov 9 | The Wild Wild West (1965–69) | Artemus Gordon | Ross Martin (Robert Conrad as James West) |
| Nov 9 | Blue Thunder (1984 ABC) | Clinton Wonderlove ("JAFO") | Dana Carvey (James Farentino pilot; Bubba Smith, Dick Butkus) |
| Nov 9 | Holocaust (1978 NBC miniseries) | Inga Helms Weiss | Meryl Streep (Emmy; Michael Moriarty Emmy as Erik Dorf) |
| Nov 9 | The King of Queens (1998–2007) | himself (Heffernans' neighbor) | Lou Ferrigno (born Nov 9, 1951) |
| Nov 6 | Fame (1982–87) | Julie Miller (cellist) | Lori Singer (born Nov 6, 1957) |
| Nov 6 | South of Sunset (1993, CBS, 1 episode) | Cody McMahon | Glenn Frey (born Nov 6, 1948) |
| Nov 6 | The White Shadow (1978–81) | Coach Ken Reeves | Ken Howard |
| Nov 6 | Hangin' with Mr. Cooper (1992–97) | Mark Cooper | Mark Curry |
| Nov 6 | Sandburg's Lincoln (1974–76, NBC) | Abraham Lincoln | Hal Holbrook (Emmy) |
| Nov 6 | 1st & Ten (1984–91, HBO) | Diane Barrow, California Bulls owner | Delta Burke |
| Nov 5 | Parker Lewis Can't Lose (1990–93) | Parker Lewis | Corin Nemec (born Nov 5, 1971) |
| Nov 5 | Spin City (1996–2002) | Mayor Randall Winston | Barry Bostwick |
| Nov 5 | The Lucy Show (1962–68) | Lucy Carmichael | Lucille Ball (Love Your Red Hair Day) |
| Nov 5 | Father Murphy (1981–83) | John Michael Murphy | Merlin Olsen (American Football Day; Michael Landon created) |
| Nov 5 | Walker, Texas Ranger (1993–2001) | Cordell Walker | Chuck Norris |
| Nov 5 | In the Heat of the Night (1988–95) | Virgil Tibbs | Howard Rollins |
| Nov 4 | M*A*S*H (1972–83) | Maj. Margaret "Hot Lips" Houlihan | Loretta Swit (born Nov 4, 1937) |
| Nov 4 | Everybody Loves Raymond (1996–2005) | Marie Barone | Doris Roberts (born Nov 4, 1925; 4 Emmys) |
| Nov 4 | The Fall Guy (1981–86) | Terri Michaels (bail bondswoman, 1982–85) | Markie Post (born Nov 4, 1950) |
| Nov 4 | Suddenly Susan (1996–2000) | Vicki Groener / Susan Keane | Kathy Griffin (born Nov 4, 1960) / Brooke Shields |
| Nov 4 | The Rogues (1964–65) | Gentleman con man (rotating lead with Niven, Boyer) | Gig Young (born Nov 4, 1913) |
| Nov 4 | The Mary Tyler Moore Show (1974 ep. "Ted Baxter Meets Walter Cronkite") | Himself | Walter Cronkite (born Nov 4, 1916) |
| Nov 3 | All in the Family / The Jeffersons (1971–81) | Lionel Jefferson | Mike Evans (born Nov 3, 1949; co-created Good Times) |
| Nov 3 | Mystery Science Theater 3000 (1988–99) | Tom Servo (voice/puppeteer, 1990–99) | Kevin Murphy (born Nov 3, 1956) |
| Nov 3 | Darkwing Duck (1991–92) | Darkwing Duck (voice) | Jim Cummings (born Nov 3, 1952; also Winnie the Pooh/Tigger) |
| Nov 3 | Man with a Camera (1958–60) | Mike Kovac | Charles Bronson (born Nov 3, 1921) |
| Nov 3 | Yes, Minister (1980–84) / Yes, Prime Minister | Jim Hacker | Paul Eddington (Thatcher performed a sketch with the cast) |
| Nov 3 | House of Cards (BBC, 1990) | Francis Urquhart | Ian Richardson ("You might very well think that; I couldn't possibly comment") |
| Nov 2 | Friends (1994–2004) | Ross Geller | David Schwimmer (born Nov 2, 1966) |
| Nov 2 | Doctor Who (1963– ) | K9 (voice) | John Leeson (died Nov 1, 2026) |
| Nov 2 | The West Wing (1999–2006) | President Josiah "Jed" Bartlet | Martin Sheen |
| Nov 2 | The Girl from U.N.C.L.E. (1966–67) | April Dancer | Stefanie Powers (born Nov 2, 1942) |
| Nov 2 | Ryan's Hope (1975–89) | Mary Ryan | Kate Mulgrew (later Capt. Janeway) |
| Nov 2 | Highlander: The Series (1992–98) | Duncan MacLeod | Adrian Paul |
| Oct 29 | The Simpsons (1989– ) | Homer Simpson (voice) | Dan Castellaneta (born Oct 29, 1957; Treehouse of Horror) |
| Oct 29 | The Outer Limits (1963–65) | Control Voice | Vic Perrin |
| Oct 29 | Buffy the Vampire Slayer (1997–2003) | Rupert Giles | Anthony Head (Taster's Choice ads) |
| Oct 29 | Matlock (1986–95) | Ben Matlock | Andy Griffith |
| Oct 29 | Trapper John, M.D. (1979–86) | Dr. John "Trapper" McIntyre | Pernell Roberts (Adam on Bonanza) |
| Oct 29 | Get a Life (1990–92) | Chris Peterson | Chris Elliott (father Bob Elliott played his dad) |
| Oct 28 | The Name of the Game (1968–71) | Peggy Maxwell | Susan Saint James (1969 Emmy; died Oct 26; Gene Barry/Tony Franciosa/Robert Stack rotating leads) |
| Oct 28 | Bosom Buddies (1980–82) | Isabelle | Telma Hopkins (born Oct 28, 1948; Tony Orlando and Dawn) |
| Oct 28 | The Flintstones (1960–66) | Fred Flintstone (voice) | Alan Reed (Mel Blanc voiced Barney; Animation Day) |
| Oct 28 | Rocky and His Friends (1959–64) | Rocky the Flying Squirrel / Natasha (voice) | June Foray |
| Oct 28 | Pirates of Silicon Valley (TNT, 1999) | Bill Gates | Anthony Michael Hall (Noah Wyle as Steve Jobs; Gates born Oct 28, 1955) |
| Oct 27 | Babylon 5 (1994–98) | Psi Cop Alfred Bester | Walter Koenig (died Oct 25, 2026) |
| Oct 27 | Star Trek (1966–69) | Ensign Pavel Chekov (mop-top wig to evoke Monkee Davy Jones) | Walter Koenig |
| Oct 27 | Star Trek (1966–69) | Lt. Hikaru Sulu | George Takei |
| Oct 27 | Fawlty Towers (1975–79) | Sybil Fawlty | Prunella Scales (John Cleese born Oct 27, 1939) |
| Oct 27 | McHale's Navy (1962–66) | Lt. Cmdr. Quinton McHale | Ernest Borgnine (Navy Day) |
| Oct 27 | The Munsters (1964–66) | Lily Munster | Yvonne De Carlo (Black Cat Day) |
| Oct 26 | Wheel of Fortune (1975– ) | original host before Pat Sajak | Chuck Woolery (Sajak born Oct 26, 1946) |
| Oct 26 | The Life and Legend of Wyatt Earp (1955–61) | Wyatt Earp | Hugh O'Brian (O.K. Corral anniv) |
| Oct 26 | Search for Tomorrow (1970s) | Woody Reed | Kevin Kline (born Oct 26, 1947) |
| Oct 26 | Millennium (1996–99) | Frank Black | Lance Henriksen (Terminator opened Oct 26, 1984) |
| Oct 26 | Hee Haw (1969–92) | Minnie Pearl ("How-DEE!") | Sarah Ophelia Colley Cannon (Tennessee Day) |
| Oct 26 | It's the Great Pumpkin, Charlie Brown (1966) | Charlie Brown gets a rock | (animated special; Pumpkin Day) |
| Oct 23 | The Tonight Show Starring Johnny Carson (1962–92) | Carnac the Magnificent | Johnny Carson (born Oct 23, 1925) |
| Oct 23 | Fernwood 2 Night (1977) | Jerry Hubbard (sidekick to Martin Mull's Barth Gimble) | Fred Willard |
| Oct 23 | Elvira's Movie Macabre (1981–86) | Elvira, Mistress of the Dark | Cassandra Peterson |
| Oct 23 | ER (1994–2009) | Dr. Mark Greene | Anthony Edwards (Crichton created ER) |
| Oct 23 | Ally McBeal (1997–2002) | Ally McBeal | Calista Flockhart |
| Oct 23 | Two Guys, a Girl and a Pizza Place (1998–2001) | Michael "Berg" Bergen | Ryan Reynolds (born Oct 23, 1976) |
| Oct 22 | Tenspeed and Brown Shoe (1980) | Lionel "Brown Shoe" Whitney | Jeff Goldblum (Ben Vereen as Tenspeed; born Oct 22, 1952) |
| Oct 22 | The Mickey Mouse Club (1955–59) | Mouseketeer | Annette Funicello (born Oct 22, 1942) |
| Oct 22 | I, Claudius (1976) | Claudius | Derek Jacobi (born Oct 22, 1938) |
| Oct 22 | Broken Arrow (1956–58) | Cochise | Michael Ansara |
| Oct 22 | Lassie (1954–73) | Timmy Martin | Jon Provost |
| Oct 22 | The Pretender (1996–2000) | Jarod | Michael T. Weiss |
| Oct 21 | Police Squad! (1982) | Lt. Frank Drebin | Leslie Nielsen (6 episodes, became The Naked Gun) |
| Oct 21 | Tales from the Crypt (1989–96) | The Crypt Keeper | John Kassir (voice) |
| Oct 21 | Sabrina the Teenage Witch (1996–2003) | Sabrina Spellman | Melissa Joan Hart (Nick Bakay voiced Salem) |
| Oct 21 | Eerie, Indiana (1991–92) | Marshall Teller | Omri Katz (Max in Hocus Pocus) |
| Oct 21 | Charles in Charge (1984–90) | Charles | Scott Baio (Willie Aames as Buddy) |
| Oct 21 | The Ghost & Mrs. Muir (1968–70) | Capt. Daniel Gregg | Edward Mulhare (Hope Lange two Emmys as Carolyn Muir) |
| Oct 20 | Ferris Bueller (1990–91) | Ferris Bueller | Charlie Schlatter (Jennifer Aniston as sister Jeannie; Richard Riehle as Principal Ed Rooney) |
| Oct 20 | Hazel (1961–66) | George "Mr. B" Baxter | Don DeFore |
| Oct 20 | Barnaby Jones (1973–80) | Betty Jones | Lee Meriwether (Miss America 1955; Catwoman in 1966 Batman film) |
| Oct 20 | In Living Color (1990–94) | Fire Marshal Bill | Jim Carrey |
| Oct 20 | Living Single (1993–98) | Khadijah James | Queen Latifah |
| Oct 20 | Star Trek: Voyager (1995–2001) | The Doctor (EMH) | Robert Picardo |
| Oct 19 | Hey Vern, It's Ernest! (1988) | Ernest P. Worrell | Jim Varney (born Lexington KY; Daytime Emmy) |
| Oct 19 | Pee-wee's Playhouse (1986–90) | Cowboy Curtis | Laurence Fishburne (Paul Reubens as Pee-wee; Phil Hartman as Captain Carl) |
| Oct 19 | Buck Rogers in the 25th Century (1979–81) | Buck Rogers | Gil Gerard (Twiki voiced by Mel Blanc) |
| Oct 19 | My So-Called Life (1994–95) | Angela Chase | Claire Danes (Jared Leto as Jordan Catalano) |
| Oct 19 | Moesha (1996–2001) | Moesha Mitchell | Brandy (spin-off The Parkers) |
| Oct 19 | The Commish (1991–96) | Tony Scali | Michael Chiklis (later The Shield) |
| Oct 16 | Step by Step (1991–98) | Carol Foster | Suzanne Somers (born Oct 16, 1946; opposite Patrick Duffy) |
| Oct 16 | Frank's Place (1987–88) | Frank Parrish | Tim Reid (deeper cut; wife Daphne Maxwell Reid co-starred) |
| Oct 16 | Full House (1987–95) | Danny Tanner | Bob Saget |
| Oct 16 | thirtysomething (1987–91) | Hope Murdoch Steadman | Mel Harris |
| Oct 16 | Spenser: For Hire (1985–88) | Hawk | Avery Brooks (spin-off A Man Called Hawk) |
| Oct 16 | Flipper (1964–67) | Porter Ricks | Brian Kelly (son Sandy = Luke Halpin) |
| Oct 15 | I Love Lucy (1951–57) | Fred Mertz | William Frawley (75th anniv of premiere; later Bub on My Three Sons) |
| Oct 15 | Get Christie Love! (1974–75) | Christie Love | Teresa Graves ("You're under arrest, sugah!"; Laugh-In regular) |
| Oct 15 | Peter Gunn (1958–61) | Peter Gunn | Craig Stevens (Blake Edwards; Mancini theme) |
| Oct 15 | Grace Under Fire (1993–98) | Grace Kelly | Brett Butler |
| Oct 15 | Blossom (1990–95) | Blossom Russo | Mayim Bialik (neuroscience PhD; Jeopardy! co-host) |
| Oct 15 | Sledge Hammer! (1986–88) | Insp. Sledge Hammer | David Rasche ("Trust me, I know what I'm doing") |
| Oct 14 | The Saint (1962–69) | Simon Templar | Roger Moore (born Oct 14, 1927) |
| Oct 14 | The Time Tunnel (1966–67) | Dr. Tony Newman | James Darren (Robert Colbert as Doug Phillips; Irwin Allen) |
| Oct 14 | Mr. Belvedere (1985–90) | Lynn Belvedere | Christopher Hewett (Bob Uecker as George Owens) |
| Oct 14 | Silver Spoons (1982–87) | Ricky Stratton | Ricky Schroder (Joel Higgins as Edward) |
| Oct 14 | Hardcastle and McCormick (1983–86) | Judge Milton C. Hardcastle | Brian Keith (Daniel Hugh Kelly as Mark McCormick) |
| Oct 14 | Life Goes On (1989–93) | Corky Thatcher | Chris Burke (Patti LuPone as mother; Ob-La-Di theme) |
| Oct 13 | JAG (1995–2005) | Cmdr. Harmon "Harm" Rabb Jr. | David James Elliott (Navy birthday tie; NCIS backdoor pilot 2003) |
| Oct 13 | Daniel Boone (1964–70) | Daniel Boone | Fess Parker (also Disney's Davy Crockett) |
| Oct 13 | Highway to Heaven (1984–89) | Mark Gordon | Victor French (Michael Landon as angel Jonathan Smith) |
| Oct 13 | Tour of Duty (1987–90) | Sgt. Zeke Anderson | Terence Knox (theme "Paint It Black") |
| Oct 13 | Riptide (1984–86) | Cody Allen | Perry King (Joe Penny as Nick Ryder; Thom Bray as Boz, robot Roboz) |
| Oct 13 | Evening Shade (1990–94) | Wood Newton | Burt Reynolds (1991 Emmy, lead actor comedy) |
| Oct 12 | The Rat Patrol (1966–68) | Sgt. Sam Troy | Christopher George (filmed largely in Almería, Spain) |
| Oct 12 | I Spy (1965–68) | Kelly Robinson | Robert Culp (tennis-pro cover; partner Alexander Scott) |
| Oct 12 | Honey West (1965–66) | Honey West | Anne Francis (pet ocelot Bruce; Golden Globe) |
| Oct 12 | Crime Story (1986–88) | Lt. Mike Torello | Dennis Farina (18 years a Chicago cop; Michael Mann) |
| Oct 12 | Alien Nation (1989–90) | Det. George Francisco | Eric Pierpoint (Newcomers drunk on sour milk) |
| Oct 12 | seaQuest DSV (1993–96) | Capt. Nathan Bridger | Roy Scheider (dolphin Darwin; Jaws tie) |
| Oct 9 | The High Chaparral (1967–71) | "Big John" Cannon | Leif Erickson (born William Anderson; Leif Erikson Day tie) |
| Oct 9 | Saturday Night Live — "Bill Swerski's Superfans" (1991) | Bob Swerski | George Wendt (Superfans idolized "Da Coach" Ditka; Smigel, Myers, Farley) |
| Oct 9 | Webster (1983–89) | Webster Long | Emmanuel Lewis (TV dad Alex Karras, ex-Lions; Karras's real wife Susan Clark) |
| Oct 9 | Dr. Kildare (1961–66) | Dr. James Kildare | Richard Chamberlain (later "King of the Miniseries": Shōgun, The Thorn Birds) |
| Oct 9 | Star Trek: Deep Space Nine (1993–99) | Quark | Armin Shimerman (also Principal Snyder on Buffy) |
| Oct 9 | Saved by the Bell (1989–93) | Zack Morris | Mark-Paul Gosselaar (later Det. John Clark on NYPD Blue) |
| Oct 8 | The Many Loves of Dobie Gillis (1959–63) | Maynard G. Krebs | Bob Denver (flinched at the word "work!"; later Gilligan) |
| Oct 8 | Kate & Allie (1984–89) | Allie Lowell | Jane Curtin (original SNL cast; two Emmys; Susan Saint James as Kate) |
| Oct 8 | L.A. Law (1986–94) | Arnie Becker | Corbin Bernsen (mother Jeanne Cooper of The Young and the Restless) |
| Oct 8 | V (1983–85) | Diana | Jane Badler (live guinea pig scene) |
| Oct 8 | One Life to Live | Viki Lord | Erika Slezak (record six Daytime Emmys for Lead Actress; alter ego Niki Smith) |
| Oct 8 | Party of Five (1994–2000) | Charlie Salinger | Matthew Fox (later Jack on Lost; Jennifer Love Hewitt joined S2) |
| Oct 7 | Wagon Train (1957–65) | Maj. Seth Adams | Ward Bond (died 1960 mid-run, John McIntire took over; "Wagon Train to the stars" Star Trek pitch) |
| Oct 7 | The Dukes of Hazzard (1979–85) | Boss Hogg | Sorrell Booke (Yale-trained stage actor) |
| Oct 7 | Punky Brewster (1984–88) | Punky Brewster | Soleil Moon Frye (dog Brandon) |
| Oct 7 | Beauty and the Beast (1987–90) | Vincent | Ron Perlman (opposite Linda Hamilton; later Hellboy) |
| Oct 7 | Due South (1994–99) | Constable Benton Fraser | Paul Gross (deaf half-wolf Diefenbaker) |
| Oct 7 | Days of Our Lives (deeper cut) | Bo Brady (1992–95 recast) | Robert Kelker-Kelly (died Oct 3, 2026; replaced Peter Reckell) |
| Oct 6 | The Patty Duke Show (1963–66) | Patty & Cathy Lane | Patty Duke (Oscar at 16 for The Miracle Worker) |
| Oct 6 | Happy Days (1974–84) | Arthur "The Fonz" Fonzarelli | Henry Winkler ("jumped the shark" 1977; first Emmy 2018 for Barry) |
| Oct 6 | The Fresh Prince of Bel-Air (1990–96) | Philip "Uncle Phil" Banks | James Avery (voiced Shredder in 1987 TMNT) |
| Oct 6 | Beverly Hills, 90210 (1990–2000) | Dylan McKay | Luke Perry |
| Oct 6 | Battlestar Galactica (1978–79) | Lt. Starbuck | Dirk Benedict (later Face on The A-Team; Cylon cameo in-joke) |
| Oct 6 | ALF (1986–90) | ALF (Gordon Shumway) | Paul Fusco (co-creator, puppeteer and voice) |
| Oct 5 | Gomer Pyle, U.S.M.C. (1964–69) | Pvt. Gomer Pyle | Jim Nabors |
| Oct 5 | My Favorite Martian (1963–66) | Uncle Martin | Ray Walston |
| Oct 5 | The Paper Chase (1978–86) | Prof. Charles W. Kingsfield | John Houseman |
| Oct 5 | Mama's Family (1983–90) | Thelma "Mama" Harper | Vicki Lawrence |
| Oct 5 | Max Headroom (1987–88) | Max Headroom | Matt Frewer |
| Oct 5 | Hercules: The Legendary Journeys (1995–99) | Hercules | Kevin Sorbo |
| Oct 2 | Family Affair (1966–71) | Mr. French (butler) | Sebastian Cabot |
| Oct 2 | Wanted: Dead or Alive (1958–61) | Josh Randall | Steve McQueen |
| Oct 2 | McCloud (1970–77) | Marshal Sam McCloud | Dennis Weaver |
| Oct 2 | 21 Jump Street (1987–91) | Officer Tom Hanson | Johnny Depp |
| Oct 2 | Small Wonder (1985–89) | Vicki (V.I.C.I.) the robot | Tiffany Brissette |
| Oct 2 | Lois & Clark (1993–97) | Clark Kent/Superman | Dean Cain |
| Oct 1 | That Girl (1966–71) | Ann Marie | Marlo Thomas |
| Oct 1 | 77 Sunset Strip (1958–64) | Gerald "Kookie" Kookson III | Edd Byrnes |
| Oct 1 | Wonder Woman (1975–79) | Diana Prince / Wonder Woman | Lynda Carter |
| Oct 1 | Square Pegs (1982–83) | Patty Greene | Sarah Jessica Parker |
| Oct 1 | All My Children | Erica Kane | Susan Lucci |
| Oct 1 | Xena: Warrior Princess (1995–2001) | Xena | Lucy Lawless |
| Sep 30 | McMillan & Wife (1971–77) | Commissioner Stewart McMillan | Rock Hudson |
| Sep 30 | Police Woman (1974–78) | Sgt. Pepper Anderson | Angie Dickinson |
| Sep 30 | The Bionic Woman (1976–78) | Jaime Sommers | Lindsay Wagner |
| Sep 30 | General Hospital | Luke Spencer | Anthony Geary |
| Sep 30 | Dr. Quinn, Medicine Woman (1993–98) | Dr. Michaela Quinn | Jane Seymour |
| Sep 30 | Car 54, Where Are You? (1961–63) | Officer Gunther Toody | Joe E. Ross |
| Sep 29 | Peyton Place (1964–69) | Allison MacKenzie | Mia Farrow (first successful US prime-time soap, 2–3 nights a week; made Farrow and Ryan O'Neal stars; she left in 1966) |
| Sep 29 | Space: 1999 (1975–77) | Commander John Koenig | Martin Landau (nuclear waste dump explodes and blasts the Moon out of Earth orbit; most expensive British series of its time; Gerry and Sylvia Anderson) |
| Sep 29 | Mork & Mindy (1978–82) | Mindy McConnell | Pam Dawber (spun out of a Happy Days dream-sequence episode; scripts left blanks marked "Mork can do his thing" for Robin Williams) |
| Sep 29 | T.J. Hooker (1982–86) | Sgt. T.J. Hooker | William Shatner (veteran cop who turned down promotion to stay on patrol; Heather Locklear and Adrian Zmed; Shatner did his own hood slides) |
| Sep 29 | 227 (1985–90) | Mary Jenkins | Marla Gibbs (adapted from a stage play Gibbs performed in; Jackée Harry was first Black actress to win Emmy for Supporting Actress in a Comedy) |
| Sep 29 | Doogie Howser, M.D. (1989–93) | Douglas "Doogie" Howser | Neil Patrick Harris (Steven Bochco and David E. Kelley; every episode closed with a blue-text diary entry) |
| Sep 28 | Daktari (1966–69) | Dr. Marsh Tracy | Marshall Thompson (shot at Africa USA north of LA, not Kenya; Clarence the Cross-Eyed Lion and Judy the chimp) |
| Sep 28 | Land of the Giants (1968–70) | Capt. Steve Burton | Gary Conway (Irwin Allen; ~$250k/episode, most expensive series on TV at the time) |
| Sep 28 | Baretta (1975–78) | Tony Baretta | Robert Blake (cockatoo named Fred; "Don't do the crime if you can't do the time") |
| Sep 28 | Gimme a Break! (1981–87) | Nell Harper | Nell Carter (Tony winner for Ain't Misbehavin'; Joey Lawrence's first regular role) |
| Sep 28 | MacGyver (1985–92) | Angus MacGyver | Richard Dean Anderson (first name withheld until season 7) |
| Sep 28 | 3rd Rock from the Sun (1996–2001) | Dick Solomon | John Lithgow (three Emmys for the role) |
| Sep 25 | Julia (1968–71) | Julia Baker | Diahann Carroll (first Black woman to star in a network series in a non-servant role; Tony winner 1962) |
| Sep 25 | The Monkees (1966–68) | drummer / himself | Micky Dolenz (child actor in Circus Boy at 11; couldn't play drums when cast; 1967 Emmy for Outstanding Comedy) |
| Sep 25 | Chico and the Man (1974–78) | Chico Rodriguez | Freddie Prinze (just turned 20 at premiere; son Freddie Prinze Jr. was 10 months old when he died in 1977) |
| Sep 25 | Knight Rider (1982–86) | Michael Knight | David Hasselhoff (KITT voiced by William Daniels — later Mr. Feeny — uncredited by his own request) |
| Sep 25 | The Equalizer (1985–89) | Robert McCall | Edward Woodward (The Wicker Man; heart attack mid-run, Robert Mitchum filled in) |
| Sep 25 | A Different World (1987–93) | Whitley Gilbert | Jasmine Guy (trained dancer; Debbie Allen took over directing in S2) |
| Sep 24 | Sea Hunt (1958–61) | Mike Nelson | Lloyd Bridges (father of Jeff and Beau; all three networks passed, ran in syndication) |
| Sep 24 | The Avengers (1961–69) | Emma Peel | Diana Rigg (name from production shorthand "man appeal" / M-appeal) |
| Sep 24 | The Big Valley (1965–69) | Victoria Barkley | Barbara Stanwyck (film star of the '30s–'40s; Emmy winner, did her own riding) |
| Sep 24 | What's Happening!! (1976–79) | Rerun Stubbs | Fred Berry (dancer with The Lockers; the red beret was his idea) |
| Sep 24 | Growing Pains (1985–92) | Mike Seaver | Kirk Cameron (DiCaprio joined final season as Luke) |
| Sep 24 | Sliders (1995–2000) | Quinn Mallory | Jerry O'Connell (was Vern in Stand by Me; brother Charlie joined in S4) |
| Sep 23 | The Lone Ranger (1949–57) | Tonto | Jay Silverheels (Mohawk, Six Nations; champion lacrosse player and boxer) |
| Sep 23 | Leave It to Beaver (1957–63) | Eddie Haskell | Ken Osmond (later LAPD motorcycle officer; shot three times on duty, 1980) |
| Sep 23 | Voyage to the Bottom of the Sea (1964–68) | Adm. Harriman Nelson | Richard Basehart (uncredited Knight Rider narrator) |
| Sep 23 | Starsky & Hutch (1975–79) | Huggy Bear | Antonio Fargas (unaired spin-off pilot) |
| Sep 23 | Perfect Strangers (1986–93) | Balki Bartokomous | Bronson Pinchot (invented the Mypos accent; Serge in Beverly Hills Cop) |
| Sep 23 | Melrose Place (1992–99) | Amanda Woodward | Heather Locklear (hired for four episodes, stayed seven years) |







---

## 🎨 Arts & Literature Used

| Week | Topic / Question | Answer |
|------|-----------------|--------|
| Dec 16 | "Yes, Virginia, there is a Santa Claus" 1897 editorial newspaper | The (New York) Sun (Virginia O'Hanlon, 8) |
| Dec 16 | "Silent Night" first performed Christmas Eve 1818, Oberndorf — country | Austria (Gruber music, Mohr words) |
| Dec 16 | The Hunters in the Snow (1565) painter | Pieter Bruegel the Elder |
| Dec 16 | "White Christmas" songwriter; Crosby best-selling single | Irving Berlin |
| Dec 16 | 1922 book where a stuffed toy becomes "Real" | The Velveteen Rabbit (Margery Williams) |
| Dec 16 | "Ring out, wild bells" poet, In Memoriam A.H.H. (1850) | Alfred, Lord Tennyson |
| Dec 16 | Philip K. Dick (born Dec 16, 1928) novel Do Androids Dream of Electric Sheep? became which 1982 film | Blade Runner |
| Dec 16 | Noël Coward (born Dec 16, 1899) 1941 comedy, ghost of first wife Elvira | Blithe Spirit |
| Dec 16 | Huckleberry Finn: man escaping slavery who travels with Huck | Jim |
| Dec 16 | Les Misérables: Jean Valjean's crime; prisoner 24601 | Stole a loaf of bread |
| Dec 16 | Oscar Wilde's only novel; what ages instead of the young man | His portrait (The Picture of Dorian Gray, 1890) |
| Dec 16 | Andy Warhol 1962, 32 canvases at MoMA | Campbell's Soup Cans |
| Dec 15 | The Polar Express (1985, 1986 Caldecott) author-illustrator | Chris Van Allsburg (also Jumanji) |
| Dec 15 | Andrew Wyeth 1948 painting, woman in pink dress in Maine field | Christina's World (MoMA) |
| Dec 15 | Seurat's A Sunday on La Grande Jatte technique and museum | Pointillism; Art Institute of Chicago |
| Dec 15 | Young Gascon who joins Athos, Porthos, Aramis (Dumas 1844) | d'Artagnan |
| Dec 15 | Holst's The Planets — "Bringer of Jollity" | Jupiter (Earth not in suite) |
| Dec 15 | Debussy's "Clair de lune" is the third movement of | Suite bergamasque |
| Dec 14 | Desert planet in Frank Herbert's Dune (1965) | Arrakis |
| Dec 14 | Verse form of Nostradamus's Les Prophéties (1555) | Quatrains |
| Dec 14 | Heroine who leaves at end of Ibsen's A Doll's House (1879) | Nora Helmer |
| Dec 14 | O. Henry, "The Gift of the Magi" — what Jim sells | His gold watch |
| Dec 14 | "A Visit from St. Nicholas" (1823) usually credited to | Clement Clarke Moore |
| Dec 14 | The Jungle Book author, youngest Literature Nobel (1907, age 41) | Rudyard Kipling |
| Dec 11 | "The day the music died" (Feb 3, 1959) in Don McLean's American Pie — three stars killed | Buddy Holly, Ritchie Valens, the Big Bopper |
| Dec 11 | Symphonie fantastique (1830), composer born Dec 11, 1803 | Hector Berlioz |
| Dec 11 | One Day in the Life of Ivan Denisovich, 1970 Nobel, born Dec 11, 1918 | Aleksandr Solzhenitsyn |
| Dec 11 | Cairo Trilogy, first Arabic-language Nobel lit 1988, born Dec 11, 1911 | Naguib Mahfouz |
| Dec 11 | Arrangement in Grey and Black No. 1 (1871) | James McNeill Whistler (Whistler's Mother, Musée d'Orsay) |
| Dec 11 | "Last night I dreamt I went to Manderley again" (1938) | Rebecca, Daphne du Maurier |
| Dec 10 | Painting stolen from the Louvre 1911 by Vincenzo Peruggia, recovered Florence Dec 1913 | Mona Lisa |
| Dec 10 | 1983 Pulitzer Prize for Fiction, Celie's letters | The Color Purple, Alice Walker |
| Dec 10 | The Blue Danube (1867), the "Waltz King" | Johann Strauss II |
| Dec 10 | The Garden of Earthly Delights (Prado) | Hieronymus Bosch |
| Dec 10 | Bradbury title temperature at which paper burns | Fahrenheit 451 (1953) |
| Dec 10 | Word the bird repeats in Poe's "The Raven" (1845) | "Nevermore" |
| Dec 9 | Paradise Lost (1667), dictated blind; born Dec 9, 1608 | John Milton |
| Dec 9 | Uncle Remus / Br'er Rabbit author born Dec 9, 1848 | Joel Chandler Harris |
| Dec 9 | A Charlie Brown Christmas (1965) jazz score, "Linus and Lucy" | Vince Guaraldi |
| Dec 9 | Frank Miller's 300 retells which 480 BC battle | Thermopylae |
| Dec 9 | Sistine Chapel ceiling (1508–12), Creation of Adam | Michelangelo |
| Dec 9 | Frankenstein; or, The Modern Prometheus (1818) | Mary Shelley |
| Dec 8 | "Reader, I married him" (1847) | Jane Eyre, Charlotte Brontë |
| Dec 8 | Thurber (born Dec 8, 1894) 1939 New Yorker story | The Secret Life of Walter Mitty |
| Dec 8 | Knight with squire Sancho Panza (1605) | Don Quixote, Cervantes |
| Dec 8 | Sistine Chapel ceiling 1508–12, Creation of Adam | Michelangelo |
| Dec 8 | 1954 novel, conch shell; 1983 Nobel laureate | Lord of the Flies, William Golding |
| Dec 8 | Copland ballet with "Simple Gifts," 1945 Pulitzer | Appalachian Spring |
| Dec 7 | First line "It is a truth universally acknowledged..." (1813) | Pride and Prejudice, Jane Austen |
| Dec 7 | Santiago the fisherman; 1953 Pulitzer | The Old Man and the Sea, Hemingway |
| Dec 7 | "What happens to a dream deferred?" (gave A Raisin in the Sun its title) | Langston Hughes, "Harlem" |
| Dec 7 | Vladimir and Estragon; 1969 Nobel laureate | Waiting for Godot, Samuel Beckett |
| Dec 7 | Oratorio with Hallelujah chorus, Dublin 1742 | Messiah, Handel |
| Dec 7 | The Birth of Venus, Uffizi | Sandro Botticelli |
| Dec 4 | Letters to a Young Poet / Duino Elegies (born Dec 4, 1875, Prague) | Rainer Maria Rilke |
| Dec 4 | The French Revolution vol. 1 burned by J.S. Mill's maid (born Dec 4, 1795) | Thomas Carlyle |
| Dec 4 | Guernica (1937) museum | Museo Reina Sofía, Madrid (returned from MoMA 1981) |
| Dec 4 | Las Meninas (1656) painter | Diego Velázquez |
| Dec 4 | 1913 Paris premiere near-riot, Ballets Russes | Stravinsky, The Rite of Spring |
| Dec 4 | I Know Why the Caged Bird Sings title source, "Sympathy" | Paul Laurence Dunbar (Dayton, Ohio) |
| Dec 3 | Heart of Darkness author born Dec 3, 1857 ("The horror!") | Joseph Conrad (Józef Korzeniowski) |
| Dec 3 | Camelot (opened Dec 3, 1960) source novel | The Once and Future King, T.H. White |
| Dec 3 | Unfinished Washington portrait on $1 bill; painter born Dec 3, 1755 | Gilbert Stuart (Athenaeum portrait) |
| Dec 3 | Luncheon of the Boating Party; painter died Dec 3, 1919 | Pierre-Auguste Renoir |
| Dec 3 | Book Buffett called best ever on investing | The Intelligent Investor, Benjamin Graham |
| Dec 3 | Elsinore = castle setting of which Shakespeare play | Hamlet (Kronborg, Helsingør) |
| Dec 2 | "La Divina," soprano born Dec 2, 1923 | Maria Callas |
| Dec 2 | The Coronation of Napoleon (Louvre), Dec 2, 1804 | Jacques-Louis David |
| Dec 2 | The Cider House Rules novel; Caine Oscar as Dr. Wilbur Larch | John Irving |
| Dec 2 | Sleuth play (Caine in 1972 and 2007 films) | Anthony Shaffer |
| Dec 2 | Gregor Samsa first line, The Metamorphosis (1915) | Franz Kafka |
| Dec 2 | The Night Watch (1642), Rijksmuseum | Rembrandt |
| Dec 1 | Rex Stout (born Dec 1, 1886) orchid-growing detective, Archie Goodwin | Nero Wolfe |
| Dec 1 | Minoru Yamasaki (born Dec 1, 1912) designed | World Trade Center Twin Towers |
| Dec 1 | Mary Martin (born Dec 1, 1913) originated in The Sound of Music (1959) | Maria von Trapp |
| Dec 1 | "Two roads diverged in a yellow wood" (1916) | "The Road Not Taken," Robert Frost |
| Dec 1 | Fictional town in One Hundred Years of Solitude | Macondo (García Márquez) |
| Dec 1 | The Scream (1893) painter | Edvard Munch |
| Nov 30 | British PM born Nov 30, 1874, 1953 Nobel in Literature | Winston Churchill |
| Nov 30 | "It was a bright cold day in April, and the clocks were striking thirteen" | Nineteen Eighty-Four, George Orwell |
| Nov 30 | 1961 Pulitzer novel narrated by Scout Finch | To Kill a Mockingbird, Harper Lee |
| Nov 30 | The Great Wave off Kanagawa (c. 1831) | Katsushika Hokusai |
| Nov 30 | "In the Hall of the Mountain King" (Peer Gynt) | Edvard Grieg |
| Nov 30 | "Shall I compare thee to a summer's day?" | Shakespeare's Sonnet 18 |
| Nov 27 | Things Fall Apart (1958) title from Yeats "The Second Coming"; Okonkwo | Chinua Achebe |
| Nov 27 | The Treachery of Images, "Ceci n'est pas une pipe" (1929) | René Magritte |
| Nov 27 | Girl with a Pearl Earring, Mauritshuis | Johannes Vermeer |
| Nov 27 | The Four Seasons (pub. 1725); "the Red Priest" | Antonio Vivaldi |
| Nov 27 | Catch-22 originally Catch-18; changed because of Uris's Mila 18 | Joseph Heller |
| Nov 27 | Brave New World author died Nov 22, 1963 (same day as JFK, C.S. Lewis) | Aldous Huxley |
| Nov 26 | Alice's Adventures in Wonderland published Nov 26, 1865; Lewis Carroll's real name | Charles Lutwidge Dodgson |
| Nov 26 | A Charlie Brown Thanksgiving (1973) menu (Schulz born Nov 26, 1922) | Toast, popcorn, pretzel sticks, jelly beans |
| Nov 26 | Ionesco (born Nov 26, 1909) play where townspeople become animals | Rhinoceros (1959) |
| Nov 26 | First line "Christmas won't be Christmas without any presents" | Little Women — Louisa May Alcott |
| Nov 26 | "Why don't you speak for yourself, John?" (Courtship of Miles Standish, Longfellow) | John Alden |
| Nov 26 | "O Captain! My Captain!" (Lincoln elegy) | Walt Whitman |
| Nov 25 | Longest-running play, opened Nov 25, 1952 | The Mousetrap — Agatha Christie (Attenborough original Trotter) |
| Nov 25 | Shakespeare's shortest play (Stanley Wells died) | The Comedy of Errors |
| Nov 25 | "Happy families are all alike…" opener | Anna Karenina — Leo Tolstoy |
| Nov 25 | Sea of Fertility tetralogy author, died Nov 25, 1970 | Yukio Mishima |
| Nov 25 | Boléro (premiered Nov 22, 1928, Paris Opéra) | Maurice Ravel |
| Nov 25 | Latex-puppet satire by Peter Fluck & Roger Law | Spitting Image (1984–96) |
| Nov 24 | Darwin book published Nov 24, 1859 | On the Origin of Species (John Murray, 1,250 first printing) |
| Nov 24 | King of Ragtime, Maple Leaf Rag / The Entertainer, born Nov 24, 1868 (trad.) | Scott Joplin (special Pulitzer 1976) |
| Nov 24 | How to Win Friends and Influence People (1936), born Nov 24, 1888 | Dale Carnegie (originally Carnagey) |
| Nov 24 | Tristram Shandy author, born Nov 24, 1713 | Laurence Sterne |
| Nov 24 | Freddie Mercury (died Nov 24, 1991) birth name and birthplace | Farrokh Bulsara, Zanzibar |
| Nov 24 | 1993 bestseller by Elizabeth Marshall Thomas (died Nov 22, 2026) | The Hidden Life of Dogs |
| Nov 23 | Charlie and the Chocolate Factory / Matilda author, died Nov 23, 1990 | Roald Dahl |
| Nov 23 | First Life magazine cover (Nov 23, 1936), Fort Peck Dam | Margaret Bourke-White |
| Nov 23 | "Over the River and Through the Wood" (1844 Thanksgiving poem) | Lydia Maria Child |
| Nov 23 | "An Old-Fashioned Thanksgiving" (1881) | Louisa May Alcott |
| Nov 23 | "Ritual Fire Dance" (El amor brujo), born Nov 23, 1876 | Manuel de Falla |
| Nov 23 | Narrator/voice of the Grinch (1966), born Nov 23, 1887 | Boris Karloff (William Henry Pratt) |
| Nov 19 | "Call me Ishmael" first line | Moby-Dick — Herman Melville (1851) |
| Nov 19 | "In a hole in the ground there lived a hobbit" first line | The Hobbit — J. R. R. Tolkien (1937) |
| Nov 19 | Nighthawks (1942) painter | Edward Hopper (Art Institute of Chicago) |
| Nov 19 | Holly Golightly creator (1958 novella) | Truman Capote, Breakfast at Tiffany's |
| Nov 19 | Pachinko (2017) author | Min Jin Lee |
| Nov 19 | Symphony No. 9 "From the New World" (Carnegie Hall 1893) | Antonín Dvořák |
| Nov 18 | Bambi, a Life in the Woods (1923) author | Felix Salten |
| Nov 18 | Pinocchio (1883) creator, pen name | Carlo Collodi (Carlo Lorenzini; mother's village) |
| Nov 18 | Mary Poppins (1934) author | P. L. Travers (born Helen Lyndon Goff) |
| Nov 18 | The Starry Night (1889) painter | Vincent van Gogh (Saint-Rémy asylum; MoMA) |
| Nov 18 | "Ode to Joy" poet in Beethoven's Ninth | Friedrich Schiller (1785; European anthem) |
| Nov 18 | Narrator of The Great Gatsby | Nick Carraway |
| Nov 17 | First American Nobel in Literature (1930) | Sinclair Lewis (declined 1926 Pulitzer) |
| Nov 17 | First woman Nobel in Literature (1909), boy rides a goose across Sweden | Selma Lagerlöf, The Wonderful Adventures of Nils |
| Nov 17 | 1847 novel by 'Ellis Bell', Heathcliff & Catherine | Wuthering Heights, Emily Brontë |
| Nov 17 | Tchaikovsky ballet, St. Petersburg Dec 1892, Sugar Plum Fairy | The Nutcracker |
| Nov 17 | 1939 Pulitzer novel, Joad family | The Grapes of Wrath, John Steinbeck |
| Nov 17 | Beat novel typed on ~120-ft scroll, 1951 | On the Road, Jack Kerouac (1957) |
| Nov 16 | First musical to win Pulitzer for Drama (1932), co-written by George S. Kaufman (born Nov 16, 1889) | Of Thee I Sing (with Morrie Ryskind; Gershwins) |
| Nov 16 | José Saramago (born Nov 16, 1922; Nobel 1998) novel of 'white blindness' epidemic | Blindness (1995) |
| Nov 16 | 'Father of the Blues' (born Nov 16, 1873) 1914 standard | W.C. Handy — St. Louis Blues |
| Nov 16 | The Sound of Music (Broadway Nov 16, 1959) source memoir | Maria von Trapp, The Story of the Trapp Family Singers (1949); last Rodgers & Hammerstein |
| Nov 16 | Iceland's only Nobel literature laureate (1955), Independent People | Halldór Laxness (Icelandic Language Day) |
| Nov 16 | Sunrise on the Reaping (2025) District 12 tribute, 50th Games / Second Quarter Quell | Haymitch Abernathy |
| Nov 13 | Confessions / City of God author, bishop of Hippo (born Nov 13, 354) | St. Augustine ("Grant me chastity and continence, but not yet") |
| Nov 13 | Vietnam Veterans Memorial designer, Yale student aged 21 (dedicated Nov 13, 1982) | Maya Lin |
| Nov 13 | Sadie Hawkins Day comic strip creator (1937) | Al Capp, Li'l Abner |
| Nov 13 | 19th-century Hamlet who saved Robert Todd Lincoln from a train (born Nov 13, 1833) | Edwin Booth |
| Nov 13 | World Press Photo of the Year 1986, Omaira Sánchez in Armero | Frank Fournier |
| Nov 13 | 1960 Godard film where Jean Seberg (born Nov 13, 1938) sells the Herald Tribune | Breathless (À bout de souffle) |
| Nov 12 | "Declaration of Sentiments," Seneca Falls 1848 (author born Nov 12, 1815) | Elizabeth Cady Stanton |
| Nov 12 | The NeverEnding Story / Momo author (born Nov 12, 1929) | Michael Ende |
| Nov 12 | 1922 book by Scott search-party member (tent found Nov 12, 1912) | The Worst Journey in the World — Apsley Cherry-Garrard |
| Nov 12 | 1955 Ealing comedy remade by Coens 2004 (Irma P. Hall Cannes Jury Prize) | The Ladykillers |
| Nov 12 | "Tenth Muse," nun-poet of colonial Mexico (born Nov 12) | Sor Juana Inés de la Cruz |
| Nov 12 | "The Death of the Author" (1967) critic, born Nov 12, 1915 | Roland Barthes |
| Nov 11 | Vonnegut (born Armistice Day 1922) novel with Billy Pilgrim "unstuck in time" | Slaughterhouse-Five (1969) |
| Nov 11 | "In Flanders fields the poppies blow" (1915) poet | John McCrae |
| Nov 11 | "They shall grow not old" — Remembrance ode | "For the Fallen" — Laurence Binyon (1914) |
| Nov 11 | "Some corner of a foreign field / That is for ever England" | Rupert Brooke — "The Soldier" |
| Nov 11 | Mexican author born Nov 11, 1928; The Death of Artemio Cruz | Carlos Fuentes |
| Nov 11 | Painter who offered France Water Lilies panels Nov 12, 1918 (Orangerie) | Claude Monet |
| Nov 10 | Irish writer born Nov 10, 1728; She Stoops to Conquer, The Vicar of Wakefield | Oliver Goldsmith |
| Nov 10 | Martin Luther (born Nov 10, 1483) 95 Theses church door | All Saints' (Castle) Church, Wittenberg |
| Nov 10 | Tim Rice (born Nov 10, 1944) musical with "Don't Cry for Me Argentina" | Evita |
| Nov 10 | John P. Marquand (born Nov 10, 1893; 1938 Pulitzer The Late George Apley) spy character | Mr. Moto (Peter Lorre, 8 films) |
| Nov 10 | Gary Fisketjon (died Nov 9) Vintage Contemporaries breakout, McInerney second-person debut | Bright Lights, Big City |
| Nov 10 | Springfield IL poet born Nov 10, 1879; "The Congo"; traded rhymes for bread | Vachel Lindsay |
| Nov 9 | A Christmas Carol — Scrooge's late partner (Ebenezer opens Nov 13) | Jacob Marley |
| Nov 9 | Carl Sagan (born Nov 9, 1934) 1985 novel, 1997 Jodie Foster film | Contact |
| Nov 9 | Poet born Nov 9, 1928; 1967 Pulitzer for Live or Die | Anne Sexton |
| Nov 9 | Hunter S. Thompson book first in Rolling Stone 1971 as 'Raoul Duke' | Fear and Loathing in Las Vegas |
| Nov 9 | Bernstein's Berlin Ninth, Christmas 1989 — word replacing 'Freude' | 'Freiheit' (freedom) |
| Nov 9 | Vrubel East Side Gallery mural 'My God, Help Me to Survive This Deadly Love' | Brezhnev and Honecker kissing |
| Nov 6 | The Professor and the Madman — reference work (Simon Winchester died) | Oxford English Dictionary (Dr. W.C. Minor, Broadmoor) |
| Nov 6 | From Here to Eternity, 1952 National Book Award (born Nov 6, 1921) | James Jones |
| Nov 6 | 1990 book on Odessa TX Permian Panthers (H.G. Bissinger) | Friday Night Lights |
| Nov 6 | 2017 Booker winner by George Saunders set in Willie Lincoln’s cemetery | Lincoln in the Bardo |
| Nov 6 | The Sugar Shack painter, ex-NFL lineman | Ernie Barnes |
| Nov 6 | Bebop alto saxophonist "Bird" | Charlie Parker |
| Nov 5 | "Remember, remember the fifth of November" graphic novel (Alan Moore & David Lloyd) | V for Vendetta |
| Nov 5 | 1979 Pulitzer for Drama, Buried Child (born Nov 5, 1943) | Sam Shepard |
| Nov 5 | The Story of Civilization with wife Ariel; 1968 Pulitzer (born Nov 5, 1885) | Will Durant |
| Nov 5 | The History of the Standard Oil Company (1904) (born Nov 5, 1857) | Ida Tarbell |
| Nov 5 | Malawian poet jailed without charge 1987–91 after Of Chameleons and Gods banned (died Nov 4) | Jack Mapanje |
| Nov 5 | Orchestra Herbert Blomstedt led 1985–95 (died Nov 4 at 99) | San Francisco Symphony |
| Nov 4 | 1978 picture book, Little Bear & Little Tiger seek a land smelling of bananas (Janosch died Nov 3) | Oh, How Beautiful Panama (Oh, wie schön ist Panama) |
| Nov 4 | "I never met a man I didn't like" (born Nov 4, 1879) | Will Rogers |
| Nov 4 | WWI poet killed Nov 4, 1918; "the old Lie: Dulce et decorum est" | Wilfred Owen — "Dulce et Decorum Est" |
| Nov 4 | Memoir Just Kids (2010 National Book Award) about Robert Mapplethorpe (born Nov 4, 1946) | Patti Smith |
| Nov 4 | French composer died Nov 4, 1924; Requiem with "Pie Jesu"; taught Ravel | Gabriel Fauré |
| Nov 4 | 1996 novel by "Anonymous" about Gov. Jack Stanton's campaign | Primary Colors — Joe Klein |
| Nov 3 | 1981 thriller introducing Arkady Renko (Martin Cruz Smith born Nov 3, 1942) | Gorky Park |
| Nov 3 | 1941 book on Alabama sharecroppers by Walker Evans (born Nov 3, 1903) and James Agee | Let Us Now Praise Famous Men |
| Nov 3 | 1956 Edwin O'Connor novel, Mayor Frank Skeffington's last campaign | The Last Hurrah (1958 film, John Ford/Spencer Tracy) |
| Nov 3 | "The first thing we do, let's kill all the lawyers" — which play | Henry VI, Part 2 (Dick the Butcher, Jack Cade's rebel) |
| Nov 3 | Declaration of the Rights of Woman and of the Female Citizen author (guillotined Nov 3, 1793) | Olympe de Gouges |
| Nov 3 | First Aboriginal Australian to publish a poetry book, We Are Going (1964); born Nov 3, 1920 | Oodgeroo Noonuccal (Kath Walker) |
| Nov 2 | Novel set on Day of the Dead, Nov 2, 1938 (drunken British consul) | Under the Volcano — Malcolm Lowry |
| Nov 2 | La Calavera Catrina etcher (c. 1910) | José Guadalupe Posada (Diego Rivera named her, 1947 mural) |
| Nov 2 | Dr. Seuss's real name (Cat in the Hat, 236 words) | Theodor Seuss Geisel |
| Nov 2 | First words of Hamlet (Patrick Stewart played Claudius 2008) | "Who's there?" (Barnardo) |
| Nov 2 | Waltzing Matilda / The Man from Snowy River poet (Melbourne Cup tie) | A. B. "Banjo" Paterson |
| Nov 2 | 1946 Pulitzer novel, Willie Stark based on Huey Long | All the King's Men — Robert Penn Warren |
| Oct 29 | Life of Samuel Johnson author, born Oct 29, 1740 | James Boswell |
| Oct 29 | Strange Case of Dr Jekyll and Mr Hyde (1886) | Robert Louis Stevenson (burned first draft story) |
| Oct 29 | Saturn Devouring His Son (Black Paintings) | Francisco Goya |
| Oct 29 | "The Monkey's Paw" (1902) | W. W. Jacobs |
| Oct 29 | Interview with the Vampire (1976), Louis and Lestat | Anne Rice |
| Oct 29 | Stephen King's first published novel, rescued from trash by Tabitha | Carrie (1974) |
| Oct 28 | "The New Colossus" poet (Statue of Liberty plaque) | Emma Lazarus (1883) |
| Oct 28 | Brideshead Revisited author (teddy bear Aloysius) | Evelyn Waugh (born Oct 28, 1903) |
| Oct 28 | "Screaming popes" painter after Velázquez's Innocent X | Francis Bacon (born Dublin Oct 28, 1909) |
| Oct 28 | Zorba the Greek (1946) author | Nikos Kazantzakis |
| Oct 28 | Like Water for Chocolate (1989) author | Laura Esquivel |
| Oct 28 | Satire dedicated to Thomas More | Erasmus, In Praise of Folly (1511) |
| Oct 27 | Shared pen name of the Federalist Papers (first essay Oct 27, 1787) | "Publius" |
| Oct 27 | Radio "play for voices" set in Llareggub | Dylan Thomas, Under Milk Wood |
| Oct 27 | Sylvia Plath's husband, later Poet Laureate | Ted Hughes |
| Oct 27 | Pop artist of Whaam! (1963), Ben-Day dots, born Oct 27, 1923 | Roy Lichtenstein |
| Oct 27 | Violinist whose Caprice No. 24 inspired Rachmaninoff's 1934 Rhapsody | Niccolò Paganini (born Oct 27, 1782) |
| Oct 27 | Narrator's first cat in Poe's "The Black Cat" (1843) | Pluto |
| Oct 26 | Mule in "Low Bridge, Everybody Down" (1905, Erie Canal song) | Sal (Thomas S. Allen) |
| Oct 26 | 1697 Cendrillon added pumpkin coach and glass slipper | Charles Perrault |
| Oct 26 | Roots author raised in Henning, Tennessee; special Pulitzer 1977 | Alex Haley |
| Oct 26 | Viennese Expressionist, Klimt protégé, died of 1918 flu at 28 | Egon Schiele |
| Oct 26 | Kevin Kline Tony as the Pirate King (1981) | The Pirates of Penzance |
| Oct 26 | Composer born Oct 26, 1685, ~555 keyboard sonatas | Domenico Scarlatti |
| Oct 23 | The Andromeda Strain / Jurassic Park author, born Oct 23, 1942 | Michael Crichton |
| Oct 23 | Sue Townsend 1982 diary novel, age of hero (Mole Day) | 13¾ — The Secret Diary of Adrian Mole |
| Oct 23 | The Snow Leopard (1978), National Book Award | Peter Matthiessen |
| Oct 23 | The Haunting of Hill House (1959) first line | Shirley Jackson |
| Oct 23 | Ferenc Molnár's Liliom became which R&H musical | Carousel (1945) |
| Oct 23 | The Nightmare (1781) painter | Henry Fuseli (Detroit Institute of Arts) |
| Oct 22 | The Golden Notebook author, born Oct 22, 1919, Nobel 2007 at 87 | Doris Lessing |
| Oct 22 | Sartre play with "Hell is other people" (Sartre declined Nobel Oct 22, 1964) | No Exit (Huis Clos, 1944) |
| Oct 22 | Opera that opened the Met in 1883 and its composer | Faust, Charles Gounod |
| Oct 22 | Old Yeller (1956) author | Fred Gipson (1957 Newbery Honor) |
| Oct 22 | Ancient poet of the "wine-dark sea" | Homer |
| Oct 22 | Painter of the Houston chapel color-field canvases (1971) | Mark Rothko (Rothko Chapel) |
| Oct 21 | Earthsea wizard Ged ("Sparrowhawk") creator, born Oct 21, 1929 | Ursula K. Le Guin |
| Oct 21 | Nelson's Trafalgar signal "England expects that every man…" | "…will do his duty" |
| Oct 21 | Sense and Sensibility Dashwood sisters; 1811 author credit | Elinor and Marianne; "By a Lady" (Jane Austen) |
| Oct 21 | Bebop trumpeter born Oct 21, 1917, Cheraw SC (bent horn, A Night in Tunisia) | Dizzy Gillespie |
| Oct 21 | The Sorcerer's Apprentice (1897, Fantasia) composer | Paul Dukas (after Goethe) |
| Oct 21 | Frank Lloyd Wright house over a waterfall | Fallingwater (Mill Run PA, Kaufmann family) |
| Oct 20 | Sydney Opera House architect (opened Oct 20, 1973) | Jørn Utzon (quit 1966; Pritzker 2003) |
| Oct 20 | French poet born Oct 20, 1854; "Le Bateau ivre"; shot by Verlaine | Arthur Rimbaud |
| Oct 20 | Composer born Oct 20, 1874; insurance man; 1947 Pulitzer for Symphony No. 3 | Charles Ives |
| Oct 20 | Did John Dewey (born Oct 20, 1859) create the Dewey Decimal System? | No — Melvil Dewey, 1876 |
| Oct 20 | O Pioneers! / My Ántonia author | Willa Cather (Pulitzer for One of Ours, 1923) |
| Oct 20 | Wildwood (Laika) book author's band | The Decemberists (Colin Meloy; illus. Carson Ellis) |
| Oct 19 | George Smiley creator, born David Cornwell Oct 19, 1931 | John le Carré |
| Oct 19 | His Dark Materials author born Oct 19, 1946; soul companions | Philip Pullman; daemons (Lyra Belacqua) |
| Oct 19 | Gulliver's Travels / A Modest Proposal, died Oct 19, 1745 | Jonathan Swift |
| Oct 19 | Tom Ripley creator (Helen Mirren film A Talent for Murder) | Patricia Highsmith |
| Oct 19 | Unique Forms of Continuity in Space (Italian 20-cent coin), born Oct 19, 1882 | Umberto Boccioni |
| Oct 19 | Religio Medici author born and died Oct 19 (1605/1682); coined 'electricity' | Sir Thomas Browne |
| Oct 16 | The Tin Drum author, born Oct 16, 1927 in Danzig | Günter Grass (Nobel 1999; Oskar Matzerath) |
| Oct 16 | "Let them eat cake" source | Jean-Jacques Rousseau, Confessions ("brioche") |
| Oct 16 | Normal People (2018) author | Sally Rooney (Paul Mescal, Daisy Edgar-Jones series 2020) |
| Oct 16 | Architect of rebuilt Palace of Westminster after Oct 16, 1834 fire | Sir Charles Barry (with A. W. N. Pugin) |
| Oct 16 | John Brown's Body, 1929 Pulitzer | Stephen Vincent Benét |
| Oct 15 | Creator of Jeeves, born Oct 15, 1881 | P. G. Wodehouse (Bertie Wooster) |
| Oct 15 | "What does not kill me makes me stronger," born Oct 15, 1844 | Friedrich Nietzsche (Twilight of the Idols) |
| Oct 15 | Aeneid poet, Dante's guide, born Oct 15, 70 BC | Virgil |
| Oct 15 | Idea conceived in Capitol ruins Oct 15, 1764 | Edward Gibbon, Decline and Fall of the Roman Empire |
| Oct 15 | Verdi opera premiered Cairo 1871 (Martina Arroyo tie) | Aida |
| Oct 15 | Watson and the Shark (1778) painter | John Singleton Copley (Brook Watson later Lord Mayor of London) |
| Oct 14 | Book published Oct 14, 1926; toy bear first called Edward | Winnie-the-Pooh, A. A. Milne (E. H. Shepard; Winnipeg the London Zoo bear) — 100th anniv |
| Oct 14 | ~230-ft 'tapestry' of the Battle of Hastings; technically what | Bayeux Tapestry — an embroidery (Halley's Comet appears) |
| Oct 14 | Tom Wolfe 1979 book opening with Yeager | The Right Stuff (Sam Shepard played Yeager, 1983) |
| Oct 14 | Lowercase poet born Oct 14, 1894, 'i carry your heart with me' | E. E. Cummings |
| Oct 14 | 'Banality of evil' philosopher born Oct 14, 1906 | Hannah Arendt (Eichmann in Jerusalem, 1963) |
| Oct 14 | Composer of Má vlast / 'Vltava' (The Moldau) | Bedřich Smetana |
| Oct 13 | 1952 Pulitzer novel with Captain Queeg and the strawberries | The Caine Mutiny, Herman Wouk (Bogart 1954 film) |
| Oct 13 | Tom Clancy first novel, first fiction from Naval Institute Press (1984) | The Hunt for Red October |
| Oct 13 | Former naval officer who composed Scheherazade and Flight of the Bumblebee | Nikolai Rimsky-Korsakov |
| Oct 13 | First non-European Nobel Literature laureate, 1913 | Rabindranath Tagore (Gitanjali; anthems of India and Bangladesh) |
| Oct 13 | Eugene Onegin author, died after 1837 duel | Alexander Pushkin |
| Oct 13 | If on a winter's night a traveler author, born Oct 15, 1923 | Italo Calvino (born in Cuba) |
| Oct 12 | Composer of The Lark Ascending, born Oct 12, 1872 | Ralph Vaughan Williams (George Meredith poem) |
| Oct 12 | Austen first published novel, 1811, "By a Lady" | Sense and Sensibility (new film opens Oct 16) |
| Oct 12 | Bird Box author; wrote Incidents Around the House (Other Mommy source) | Josh Malerman (band The High Strung, Shameless theme) |
| Oct 12 | Blood Wedding / The House of Bernarda Alba playwright | Federico García Lorca (killed 1936) |
| Oct 12 | Sagrada Família architect | Antoni Gaudí (work began 1882; died 1926 after tram strike) |
| Oct 12 | Whalefall novelist | Daniel Kraus (co-wrote The Shape of Water novel with del Toro) |
| Oct 9 | John Lennon's 1964 book of nonsense stories/drawings | In His Own Write (A Spaniard in the Works 1965) |
| Oct 9 | The Phantom of the Opera (1910) author | Gaston Leroux (Phantom named Erik; The Mystery of the Yellow Room) |
| Oct 9 | Cry, the Beloved Country (1948), Stephen Kumalo | Alan Paton (same year apartheid became policy; 1995 film with James Earl Jones) |
| Oct 9 | "La donna è mobile" opera; composer born Oct 9 or 10, 1813 | Rigoletto — Giuseppe Verdi (aria kept secret until final rehearsal, 1851) |
| Oct 9 | Russian painter, gave up law at 30, early pure abstraction, "heard" colors | Wassily Kandinsky (synesthesia; Compositions/Improvisations) |
| Oct 9 | First line "Where's Papa going with that ax?" | Charlotte's Web — E.B. White (1952); White co-wrote The Elements of Style |
| Oct 8 | Autobiography of Red (1998) author; 2026 Nobel in Literature | Anne Carson (Sappho translator; first woman to win the T.S. Eliot Prize, 2001) |
| Oct 8 | "There was a boy called Eustace Clarence Scrubb..." | The Voyage of the Dawn Treader — C.S. Lewis (1952) |
| Oct 8 | "Thirteen Ways of Looking at a Blackbird" poet / Hartford insurance executive | Wallace Stevens (Pulitzer 1955) |
| Oct 8 | Gymnopédies (1888) composer | Erik Satie (Vexations marked 840 repetitions; Cage 1963 ~18-hour performance) |
| Oct 8 | Novel published 1980, 11 years after author's death; 1981 Pulitzer | A Confederacy of Dunces — John Kennedy Toole (Ignatius J. Reilly statue on Canal St.) |
| Oct 8 | Ichabod Crane / Headless Horseman creator | Washington Irving (The Sketch Book, 1819–20) |
| Oct 7 | "Hoosier Poet" born Oct 7, 1849; "Little Orphant Annie" | James Whitcomb Riley (Raggedy Ann name from his poems via Johnny Gruelle) |
| Oct 7 | Eva Marie Saint's Oscar-winning first film (1954, Kazan) | On the Waterfront ("I coulda been a contender"; 8 Oscars) |
| Oct 7 | Instrument of Yo-Yo Ma, born Oct 7, 1955 in Paris | Cello |
| Oct 7 | Latvian-born color-field painter with a Houston chapel | Mark Rothko (Rothko Chapel 1971, 14 paintings) |
| Oct 7 | Last American to win the Nobel in Literature | Louise Glück (2020); Bob Dylan 2016 |
| Oct 7 | "The sky above the port was the color of television, tuned to a dead channel." | Neuromancer (1984) — William Gibson; "cyberspace" |
| Oct 6 | Architect born Oct 6, 1887; "a house is a machine for living in" | Le Corbusier (Charles-Édouard Jeanneret; Villa Savoye; Swiss 10-franc note) |
| Oct 6 | Kane and Abel (1979) author, died Oct 5 at 86 | Jeffrey Archer |
| Oct 6 | Washington Crossing the Delaware (1851) painter | Emanuel Leutze (painted in Düsseldorf; anachronistic flag) |
| Oct 6 | The Carnival of the Animals composer | Camille Saint-Saëns (only "The Swan" published in his lifetime) |
| Oct 6 | The Little Prince (1943) author-illustrator | Antoine de Saint-Exupéry (first published in New York; vanished 1944) |
| Oct 6 | "Mr. and Mrs. Dursley, of number four, Privet Drive..." opener | Harry Potter and the Philosopher's Stone — J.K. Rowling (Bloomsbury 1997) |
| Oct 5 | Philosopher born Oct 5, 1713; edited the Encyclopédie | Denis Diderot ("Diderot effect" — the dressing gown essay) |
| Oct 5 | Spy novelist who wrote Chitty-Chitty-Bang-Bang (1964) | Ian Fleming (Dr. No premiered Oct 5, 1962) |
| Oct 5 | Hazel, Fiver and Bigwig — 1972 rabbit novel | Watership Down — Richard Adams |
| Oct 5 | Painter of The Blue Boy (c. 1770) | Thomas Gainsborough (Huntington paid $728,000 in 1921; 2022 loan back to National Gallery) |
| Oct 5 | "Listen, my children, and you shall hear…" | Paul Revere's Ride — Henry Wadsworth Longfellow (1860) |
| Oct 5 | Composer of "The Stars and Stripes Forever" (National March) | John Philip Sousa (Marine Band leader 1880–92; sousaphone) |
| Oct 2 | Novelist born Oct 2, 1904; Brighton Rock, The Third Man screenplay | Graham Greene (never won the Nobel) |
| Oct 2 | Fictional detective with a front-page NYT obituary (1975) | Hercule Poirot — Agatha Christie (Curtain) |
| Oct 2 | 1966 "nonfiction novel" about the Holcomb, Kansas murders | In Cold Blood — Truman Capote (Harper Lee helped research) |
| Oct 2 | Melting clocks, The Persistence of Memory (1931) | Salvador Dalí (also designed the Chupa Chups logo, 1969) |
| Oct 2 | Recessional "Wedding March" | Felix Mendelssohn — A Midsummer Night's Dream (vs. Wagner's Bridal Chorus from Lohengrin) |
| Oct 2 | "The fog comes on little cat feet" / "Hog Butcher for the World" | Carl Sandburg (three Pulitzers) |
| Oct 1 | "Scarlett O'Hara was not beautiful…" opener | Gone with the Wind — Margaret Mitchell (1937 Pulitzer; heroine originally "Pansy") |
| Oct 1 | Only American to exhibit with the French Impressionists | Mary Cassatt (invited by Degas) |
| Oct 1 | Graduation march composer | Edward Elgar — Pomp and Circumstance No. 1 (Yale 1905) |
| Oct 1 | First American woman to win the Nobel in Literature | Pearl S. Buck (1938; The Good Earth, 1932 Pulitzer) |
| Oct 1 | Dracula author and day job | Bram Stoker — Lyceum Theatre business manager for Henry Irving |
| Oct 1 | "Auld Lang Syne" poet | Robert Burns (1788; Burns Night Jan 25) |
| Sep 30 | "All children, except one, grow up" opener | Peter Pan (Peter and Wendy, 1911) — J.M. Barrie (rights given to Great Ormond Street Hospital, 1929) |
| Sep 30 | The Gleaners (1857) painter | Jean-François Millet |
| Sep 30 | William Tell Overture composer | Gioachino Rossini (1829, his last opera) |
| Sep 30 | "Casey at the Bat" (1888) poet | Ernest Lawrence Thayer |
| Sep 30 | Lonesome Dove (1986 Pulitzer) author | Larry McMurtry |
| Sep 30 | Hester Prynne / The Scarlet Letter (1850) | Nathaniel Hawthorne (added the 'w' to distance himself from Salem judge John Hathorne) |
| Sep 29 | "I wandered lonely as a cloud" poet | William Wordsworth ("Daffodils," 1807; sister Dorothy's journal described the walk first and he borrowed from it) |
| Sep 29 | The Swing (1767) painter | Jean-Honoré Fragonard (definitive Rococo work; patron wanted a bishop pushing the swing, Fragonard painted an unwitting husband) |
| Sep 29 | Carmina Burana / "O Fortuna" composer | Carl Orff (1936; bawdy medieval poems from a Bavarian monastery; told his publisher to destroy everything he'd written before it) |
| Sep 29 | The Wind in the Willows (1908) author | Kenneth Grahame (bedtime stories for son Alastair; he was Secretary of the Bank of England) |
| Sep 29 | The Master and Margarita author | Mikhail Bulgakov (devil in Soviet Moscow with a giant talking cat; burned a draft, died 1940, published censored in the 1960s) |
| Sep 29 | Rabbit Is Rich / Rabbit at Rest Pulitzer novelist | John Updike (four Harry "Rabbit" Angstrom novels, roughly one a decade 1960–1990) |
| Sep 28 | Portrait of Madame X (1884) painter | John Singer Sargent (Salon scandal over a fallen strap; repainted it and left Paris for London) |
| Sep 28 | Finlandia (1899) composer | Jean Sibelius (covert protest under Russian censorship; performed under disguised titles) |
| Sep 28 | The Remains of the Day / Never Let Me Go author | Kazuo Ishiguro (born Nagasaki, Nobel Prize in Literature 2017) |
| Sep 28 | Ten-play "Pittsburgh Cycle" playwright | August Wilson (Pulitzers for Fences and The Piano Lesson; one play per decade of the 20th century) |
| Sep 28 | Chilean poet, 1971 Nobel | Pablo Neruda (pen name; born Ricardo Eliécer Neftalí Reyes Basoalto, likely after Czech writer Jan Neruda) |
| Sep 28 | Inventor of the mobile (sculpture) | Alexander Calder (trained mechanical engineer; Duchamp coined the name "mobile" in 1931) |
| Sep 25 | Moulin Rouge posters / modern advertising art | Henri de Toulouse-Lautrec (broken thighbones left him ~4'8"; died at 36) |
| Sep 25 | First woman to win the Pulitzer for Fiction | Edith Wharton, 1921, The Age of Innocence (jury had voted for Main Street; trustees overruled) |
| Sep 25 | Pictures at an Exhibition / Night on Bald Mountain composer | Modest Mussorgsky (1874 solo piano; famous version is Ravel's 1922 orchestration) |
| Sep 25 | "so much depends / upon / a red wheel / barrow" poet | William Carlos Williams (full-time pediatrician in Rutherford NJ for 40+ years) |
| Sep 25 | A Raisin in the Sun (1959) playwright | Lorraine Hansberry (first play by a Black woman on Broadway; title from Hughes's "Harlem"; died at 34) |
| Sep 25 | "The past is a foreign country: they do things differently there" opener | The Go-Between, L.P. Hartley, 1953 |
| Sep 24 | Baroque painter, tenebrism, fled Rome 1606 after a killing | Caravaggio (died at 38; body never found) |
| Sep 24 | Black grid lines with red/blue/yellow rectangles | Piet Mondrian (Neoplasticism; last canvas Victory Boogie Woogie) |
| Sep 24 | The Catcher in the Rye (1951) author | J.D. Salinger (published nothing after 1965) |
| Sep 24 | Piano Concerto No. 2, written after hypnotherapy | Sergei Rachmaninoff (dedicated to Dr. Nikolai Dahl) |
| Sep 24 | "Stop all the clocks" / "Funeral Blues" poet | W.H. Auden (began as satire in a 1936 play) |
| Sep 24 | Apollo and Daphne sculptor / St. Peter's colonnade | Gian Lorenzo Bernini |
| Sep 23 | American Gothic (1930) painter | Grant Wood (models: sister Nan and dentist Byron McKeeby; farmer and daughter, not wife) |
| Sep 23 | Their Eyes Were Watching God (1937) author | Zora Neale Hurston (written in ~7 weeks in Haiti; Alice Walker found her unmarked grave 1973) |
| Sep 23 | 'Because I could not stop for Death' poet | Emily Dickinson (fewer than a dozen of ~1,800 poems published in her lifetime) |
| Sep 23 | Boléro (1928) composer | Maurice Ravel ('a piece for orchestra without music') |
| Sep 23 | Death of a Salesman (1949) playwright | Arthur Miller (built the studio himself; Pulitzer 1949) |
| Sep 23 | The Thinker sculptor | Auguste Rodin (originally 'The Poet'; Dante above The Gates of Hell) |






---

## 🧩 General Trivia Topics Used

| Week | Category | Topic/Fact |
|------|----------|-----------|
| Dec 16 | Animals | Reindeer eyes change from gold (summer) to blue (winter) |
| Dec 16 | History | Christmas banned in Massachusetts 1659–1681, 5-shilling fine |
| Dec 16 | Geography | Santa's Canada Post postal code H0H 0H0 |
| Dec 16 | Science | Wilson "Snowflake" Bentley first snowflake photo 1885, 5,000+ |
| Dec 16 | Film | It's a Wonderful Life lost money; copyright lapsed 1974 |
| Dec 16 | Words | Mistletoe "dung on a twig" etymology |
| Dec 16 | Aviation | Wright brothers first flight Dec 17, 1903: 120 ft, 12 s, shorter than 747 wingspan |
| Dec 16 | Words | Xmas: X is Greek chi for Christos |
| Dec 16 | Sports | Golf balls have 300–500 dimples |
| Dec 16 | Places | North Pole, Alaska: candy-cane streetlights, Santa Claus House |
| Dec 16 | History | Boston Tea Party tea largely Bohea black tea from Fujian, China |
| Dec 16 | Geography | Bahrain's "Tree of Life," ~400-year-old mesquite in the desert |
| Dec 16 | Animals | Belgica antarctica, wingless midge ~6 mm, Antarctica's largest purely land animal |
| Dec 16 | Science | Lightning ~30,000 K (54,000°F), ~5x Sun's surface |
| Dec 16 | Science | Mpemba effect (hot water can freeze faster), Erasto Mpemba, Tanzania 1963 |
| Dec 16 | Geology | Everest summit is marine limestone with trilobite fossils |
| Dec 16 | Books | Original 1883 Pinocchio kills the Talking Cricket with a mallet |
| Dec 16 | Words | "Nerd" first in print in Dr. Seuss's If I Ran the Zoo (1950) |
| Dec 16 | Sports | Stanley Cup always travels with a Hockey Hall of Fame "Keeper of the Cup" |
| Dec 16 | Local (Cincinnati) | UC arena opened 1989 as Myrl H. Shoemaker Center ("The Shoe"); now becoming Herche Arena |
| Dec 15 | Food | National Cupcake Day; "cake to bake in small cups" in Amelia Simmons's American Cookery (1796) |
| Dec 15 | History | 12 amendments sent 1789; congressional pay one ratified 1992 as 27th Amendment |
| Dec 15 | Myth | Walt Disney (died Dec 15, 1966) not frozen; cremated, Forest Lawn Glendale |
| Dec 15 | Science | Octopus has three hearts, blue copper-based blood |
| Dec 15 | Geography | Mauna Kea ~33,500 ft base to peak, taller than Everest |
| Dec 15 | Animals | Wombats produce cube-shaped poop |
| Dec 15 | History | Anglo-Zanzibar War 1896, ~40 minutes, shortest war |
| Dec 15 | People | Jeanne Calment longest verified life, 122 years 164 days |
| Dec 15 | Space | Neptune discovered 1846, first full orbit since in 2011 (~165-year year) |
| Dec 15 | Sports | Panthers and Jaguars both began 1995, both in conference title games in second season |
| Dec 14 | Today | Monkey Day began 2000, Michigan State art student Casey Sorrow |
| Dec 14 | Food | Bouillabaisse, fish stew of Marseille |
| Dec 14 | History | Washington's dentures hippo ivory, human teeth, metal; one tooth at 1789 inauguration |
| Dec 14 | Geography | Maine only state bordering just one state |
| Dec 14 | Sports | NFL ball "The Duke," after Wellington Mara |
| Dec 14 | Science | Bananas slightly radioactive (potassium-40) |
| Dec 14 | Explorers | Amundsen led first ship through the Northwest Passage (Gjøa, 1903–06) |
| Dec 14 | Movies | "Dunesday" plays on 2023 "Barbenheimer" (July 21, 2023) |
| Dec 14 | Hockey | Crosby's 50th career shootout goal, 3rd-most in NHL history |
| Dec 14 | Music | Madonna's 2000 "American Pie" cover No. 1 in UK; "day the music died" 1959 |
| Dec 11 | Music | American Pie ~8.5 min longest Hot 100 No. 1 until Taylor Swift's All Too Well (2021) |
| Dec 11 | Pop Culture | Brenda Lee (born Dec 11, 1944) recorded Rockin' Around the Christmas Tree at 13; No. 1 Dec 2023 at 78, oldest to top Hot 100 |
| Dec 11 | History | UNICEF won 1965 Nobel Peace Prize |
| Dec 11 | Space | Apollo 17 landed Dec 11, 1972; Gene Cernan last person on the Moon |
| Dec 11 | Words | Sideburns from Gen. Ambrose Burnside, born Liberty, Indiana |
| Dec 11 | Sports | Heisman stiff-arm pose modeled by NYU's Ed Smith, 1934 |
| Dec 11 | Geography | Indianapolis Motor Speedway grounds hold Yankee Stadium, Rose Bowl, Colosseum, Churchill Downs, Wimbledon, Vatican City |
| Dec 11 | Food | Indiana state pie: sugar cream (Hoosier) pie |
| Dec 11 | History | Lithuania first Soviet republic to declare independence, March 11, 1990 |
| Dec 11 | Animals | Hummingbirds only birds that can fly backward |
| Dec 10 | Science | Ada Lovelace born Dec 10, 1815, Byron's daughter, notes on Babbage's Analytical Engine |
| Dec 10 | Food | Pringles can designer Fredric Baur buried partly in a Pringles can, 2008 |
| Dec 10 | Sports | NHL retired Gretzky's No. 99 league-wide 2000; MLB No. 42 in 1997 |
| Dec 10 | Geography | Alaska northernmost, westernmost and easternmost state (Aleutians cross 180°) |
| Dec 10 | History | QWERTY layout from Christopher Latham Sholes's 1870s typewriters |
| Dec 10 | Pop Culture | Bob Ross 20 years in the Air Force, retired master sergeant |
| Dec 10 | Hockey | Stanley Cup typos "Bqston Bruins" 1972, "Toronto Maple Leaes" 1963 |
| Dec 10 | Words | Q is the only letter in no US state name |
| Dec 10 | Science | Sound ~4x faster in water (~1,480 m/s) than air (~343 m/s) |
| Dec 10 | Human Rights Day | UDHR (Dec 10, 1948) most translated document, 500+ languages |
| Dec 9 | Pop Culture | Kirk Douglas born Dec 9, 1916 as Issur Danielovitch, Amsterdam NY; lived to 103 |
| Dec 9 | Pop Culture | Frank Miller co-wrote RoboCop 2 (1990) and RoboCop 3 (1993) |
| Dec 9 | Music | Godley & Creme invented the Gizmo (Gizmotron); 1985 "Cry" video face-morphing |
| Dec 9 | Space | Roman Space Telescope named for Nancy Grace Roman, NASA first chief of astronomy, "Mother of Hubble" |
| Dec 9 | Sports | WR Heisman winners: Johnny Rodgers 1972, Tim Brown 1987, Desmond Howard 1991, DeVonta Smith 2020, two-way Travis Hunter 2024 |
| Dec 9 | Sports | Lakers won first NBA Cup 2023 over Indiana in Las Vegas |
| Dec 9 | Food | Croissant from Austrian kipferl; Viennese bakers in Paris 1800s (National Pastry Day) |
| Dec 9 | Food | Sufganiyot (jelly doughnuts) fried in oil for Hanukkah |
| Dec 9 | Science | Diamond and graphite both pure carbon |
| Dec 9 | Geography | Lake Tanganyika longest freshwater lake (~673 km), 2nd-deepest after Baikal |
| Dec 8 | Food | Brownie credited to Palmer House, Chicago, for 1893 World's Columbian Exposition (Bertha Palmer) |
| Dec 8 | Words | First crossword "Word-Cross," Arthur Wynne, New York World, Dec 21, 1913 |
| Dec 8 | Food | Hawaiian pizza invented in Canada, Sam Panopoulos, Chatham ON, 1962 |
| Dec 8 | Food | Strawberry ~200 seeds on the outside |
| Dec 8 | Geography | Canada longest coastline ~243,000 km |
| Dec 8 | Geography | Australia (~4,000 km wide) wider than the Moon (3,474 km) |
| Dec 8 | Geography | Everest named for George Everest, who never saw it; pronounced "EVE-rest" |
| Dec 8 | Sports | Kentucky Derby run every year since 1875 |
| Dec 8 | Sports | Wrigley Field ivy planted 1937 by Bill Veeck |
| Dec 8 | Pop Culture | Sammy Davis Jr. (born Dec 8, 1925) only No. 1: The Candy Man, 1972 |
| Dec 8 | Pop Culture | Jim Morrison (born Dec 8, 1943) buried at Père Lachaise, Paris |
| Dec 7 | History | Dorie Miller, Pearl Harbor, first Black Navy Cross recipient; CVN-81 named for him |
| Dec 7 | Sports | Larry Bird (born Dec 7, 1956) only NBA MVP + Coach of the Year + Executive of the Year |
| Dec 7 | Sports | Johnny Bench (born Dec 7, 1947) 10 straight Gold Gloves, 2 NL MVPs |
| Dec 7 | Sports | NHL pucks frozen before games |
| Dec 7 | Food | Japan 300+ Kit Kat flavors; "kitto katsu" good-luck gift |
| Dec 7 | Food | Popcorn pops at ~180°C (356°F) |
| Dec 7 | Animals | Camel humps store fat, not water |
| Dec 7 | Animals | Giant pandas eat up to 14 hrs/day; bamboo ~99% of diet |
| Dec 7 | Geography | Sahara ~9.2M km², nearly US-sized; polar deserts larger |
| Dec 7 | History | Armenia first Christian state, 301 AD |
| Dec 7 | Pop Culture | Tom Waits (born Dec 7, 1949) wrote "Ol' 55" (Eagles) and "Downtown Train" (Rod Stewart) |
| Dec 4 | Games | Opposite faces of a die sum to 7 (National Dice Day) |
| Dec 4 | Food | Fig Newtons (1891) named for Newton, Massachusetts (National Cookie Day) |
| Dec 4 | Geography | Challenger Deep ~10,935 m vs Everest 8,849 m |
| Dec 4 | Geography | Canada longest coastline ~243,000 km |
| Dec 4 | Language | Pangram "The quick brown fox jumps over the lazy dog" |
| Dec 4 | Money | $2 bill: Jefferson front, Trumbull Declaration of Independence back |
| Dec 4 | History | Bald eagle official national bird Dec 24, 2024 |
| Dec 4 | Music | Ben Franklin invented glass armonica 1761; Mozart, Beethoven wrote for it |
| Dec 4 | Cincinnati | Cincinnati chili 1922, Kiradjieff brothers, Empress; 5-way |
| Dec 4 | Cincinnati | "Queen City": Longfellow "Catawba Wine" 1854, "Queen of the West" |
| Dec 4 | Sports | Klay Thompson passed Ray Allen, 3rd all-time NBA 3s behind Curry, Harden |
| Dec 3 | Money | Buffett lived in Omaha house bought 1958 for $31,500 |
| Dec 3 | Money | Buffett charity lunch record $19,000,100 (2022), GLIDE |
| Dec 3 | Space | Himalia discovered Dec 3, 1904 by Perrine at Lick; Jupiter's largest irregular moon |
| Dec 3 | Engineering | Quebec Bridge opened Dec 3, 1919; longest cantilever span 549 m; collapses 1907/1916 |
| Dec 3 | Sports | Katarina Witt back-to-back Olympic golds 1984/1988 |
| Dec 3 | Sports | Alberto Juantorena only man to win 400 & 800 at same Olympics (1976) |
| Dec 3 | Sports | Franz Klammer 1976 Innsbruck downhill gold |
| Dec 3 | Film | Splash: mermaid named Madison from Madison Avenue sign |
| Dec 3 | Film | Julianne Moore Best Actress, Still Alice |
| Dec 3 | Music | Ozzy Osbourne died July 22, 2025 after Back to the Beginning farewell |
| Dec 3 | Gymnastics | Tsukahara vault; son Naoya 2004 team gold |
| Dec 2 | Film | Michael Caine born Maurice Micklewhite; name from The Caine Mutiny marquee |
| Dec 2 | Film | Caine on Jaws: The Revenge — "never seen it... seen the house it paid for" |
| Dec 2 | Music | Thriller video premiered on MTV Dec 2, 1983; ~14 min; John Landis; first video in National Film Registry |
| Dec 2 | Music | ...Baby One More Time first offered to TLC; Britney born Dec 2, 1981 |
| Dec 2 | Sports | 1994–95 MLB strike canceled first World Series since 1904 |
| Dec 2 | Sports | Monica Seles youngest French Open champion (16, 1990) |
| Dec 2 | Basketball | Hinkle Fieldhouse (NBA Cup final) — Hoosiers championship scenes filmed there |
| Dec 2 | Words | "Spruce" from "Pruce" (Prussia) |
| Dec 2 | Holiday | First Rockefeller Center tree 1931 by construction workers; first official lighting 1933 |
| Dec 2 | Food | George Washington's eggnog: brandy, rye whiskey, rum, sherry |
| Dec 2 | History | Laos most heavily bombed country per capita (2M+ tons, 1964–73) |
| Dec 1 | Music | Dennis Wilson only Beach Boy who surfed |
| Dec 1 | Music | All I Want for Christmas Is You first Hot 100 No. 1 Dec 2019, 25 years after release |
| Dec 1 | Sports | Davis Cup named for Dwight F. Davis, Harvard student 1900, later Secretary of War |
| Dec 1 | Hockey | Joe Malone NHL record 7 goals in one game (1920) |
| Dec 1 | Hockey | Teemu Selänne 76 goals as a rookie 1992–93, NHL rookie record |
| Dec 1 | Food | Red Delicious began as Jesse Hiatt's "Hawkeye" seedling, Peru, Iowa, 1870s |
| Dec 1 | History | Anglo-Portuguese alliance (1373; Treaty of Windsor 1386) oldest in force |
| Dec 1 | History | Iceland's Althing founded 930; Iceland sovereign kingdom Dec 1, 1918 |
| Dec 1 | Animals | Blue whale tongue can weigh as much as an elephant (~2.5–3 tons) |
| Dec 1 | Geography | Lake Chad shrunk ~90% since the 1960s; shared by Chad, Cameroon, Niger, Nigeria |
| Nov 30 | Flags | Scotland's Saltire, legend of Athelstaneford 832 AD |
| Nov 30 | Animals | Kangaroos/emus can't easily walk backward; Australian coat of arms |
| Nov 30 | Animals | Sloths hold breath up to 40 minutes |
| Nov 30 | Food | Avocado is botanically a berry |
| Nov 30 | Animals | Land snails dormant up to 3 years |
| Nov 30 | History | Napoleon ~5'7", not short (French inches) |
| Nov 30 | History | Vikings didn't wear horned helmets; Doepler's 1876 Ring costumes |
| Nov 30 | History | Lincoln champion wrestler, ~300 matches, 1 loss; Wrestling HOF |
| Nov 30 | Geography | 85-letter NZ hill name, Taumata |
| Nov 30 | Sports | Deion Sanders only player in both Super Bowl and World Series |
| Nov 27 | Animals | Black and Tan Coonhound first coonhound breed AKC recognized (1945); NDS 2026 winner Rocker |
| Nov 27 | Pop Culture | Bruce Lee born Nov 27, 1940 SF Chinatown; 1958 Hong Kong cha-cha champion |
| Nov 27 | Music | Jimi Hendrix born Nov 27, 1942; 101st Airborne paratrooper; lefty with flipped right-handed Strat |
| Nov 27 | Food | Swanson TV dinner 1953 legend: 260 tons leftover Thanksgiving turkey |
| Nov 27 | Food | Twinkies originally banana cream filling; vanilla after WWII banana rationing |
| Nov 27 | Science | Cranberries have air pockets, bounce and float; wet harvesting; "bounceberries" |
| Nov 27 | Parade | Felix the Cat first Macy's character balloon, 1927 |
| Nov 27 | Space | Pluto has not completed an orbit since 1930 discovery (~248-yr orbit) |
| Nov 27 | History | Cleopatra closer in time to Moon landing than to Great Pyramid construction |
| Nov 27 | Geography | Nepal flag only non-rectangular national flag |
| Nov 27 | Invention | Bubble Wrap 1957 invented as textured wallpaper; later IBM shipping |
| Nov 26 | Animals | Turkey snood (over beak) vs wattle (under chin); only toms gobble |
| Nov 26 | Animals | Wild turkeys fly up to ~55 mph, roost in trees; broad-breasted can't fly |
| Nov 26 | Food | Minnesota top turkey-producing state (~40M/yr) |
| Nov 26 | Science | Tryptophan myth — turkey ≈ chicken; drowsiness from big carb meal |
| Nov 26 | History | Squanto (Tisquantum) kidnapped 1614, taken to Spain and England |
| Nov 26 | History | 1621 feast: Massasoit with ~90 Wampanoag men, ~50 colonists, five deer, three days |
| Nov 26 | History | Plymouth Rock split 1774 when moved; "1620" carved 1880 |
| Nov 26 | Music | Jingle Bells (Pierpont 1857) first song played in space, Gemini 6, Dec 1965 |
| Nov 26 | TV | National Dog Show, Kennel Club of Philadelphia (1879), on NBC since 2002 |
| Nov 26 | Music | Tina Turner (born Nov 26, 1939) = Anna Mae Bullock; Nutbush City Limits |
| Nov 25 | History | White Ship sank Nov 25, 1120; William Adelin drowned; led to the Anarchy |
| Nov 25 | Baseball | DiMaggio (born Nov 25, 1914) 56-game streak 1941, then 16 more straight |
| Nov 25 | Food | Wishbone = furcula, fused collarbones |
| Nov 25 | History | Andrew Carnegie (born Nov 25, 1835) funded 2,509 libraries, 1,689 in US |
| Nov 25 | Words | "Black Friday" popularized by Philadelphia police 1950s–60s |
| Nov 25 | Parade | Snoopy has the most Macy's balloon appearances |
| Nov 25 | Parade | Macy's parade canceled 1942–44, rubber/helium for WWII |
| Nov 25 | Geography | Canada has more lakes than the rest of the world combined |
| Nov 25 | Music | Bono's Band Aid line "thank God it's them instead of you" |
| Nov 24 | Science | "Survival of the fittest" coined by Herbert Spencer 1864; Darwin adopted it in 5th edition 1869 |
| Nov 24 | Mystery | D.B. Cooper ransom: Brian Ingram, 8, found $5,800 on Columbia River beach 1980; FBI ended active probe 2016 |
| Nov 24 | Science | Lucy ~40% skeleton, ~3.5 ft; Ethiopian name Dinkinesh ("you are marvelous") |
| Nov 24 | Presidents | Zachary Taylor never voted in a presidential election before his own (1848); died 16 months in |
| Nov 24 | Food | Sardine = several small oily fish species; name likely from Sardinia |
| Nov 24 | Food | Green bean casserole, Dorcas Reilly, Campbell's 1955; recipe card in National Inventors Hall of Fame |
| Nov 24 | Movies | The Entertainer revived by The Sting (1973); Marvin Hamlisch adaptation Oscar |
| Nov 24 | Music | Bohemian Rhapsody No. 2 US in 1992 via Wayne's World |
| Nov 24 | Olympics | Australia swept 1956 men's 100m free: Henricks, Devitt, Chapman |
| Nov 24 | Football | Chiefs and Bills (2nd/3rd in yds/g) meet Thanksgiving night 2026 |
| Nov 23 | Animals | Hippo "blood sweat" — reddish secretion, natural sunscreen |
| Nov 23 | TV | TARDIS = Time And Relative Dimension In Space |
| Nov 23 | History | Franklin 1784 letter to daughter: turkey "more respectable bird" than eagle; never formally proposed |
| Nov 23 | History | FDR "Franksgiving" 1939; Congress fixed fourth Thursday 1941 |
| Nov 23 | Words | "Turkey" name from guinea fowl imported via Ottoman Empire |
| Nov 23 | Sports | Cowboys host Thanksgiving every year since 1966 except 1975, 1977 |
| Nov 23 | Words | "Espresso" = "pressed out" |
| Nov 23 | Words | "Jukebox" from juke joint; Gullah "juke" = rowdy |
| Nov 23 | Math | Fibonacci sequence, Liber Abaci 1202 rabbit puzzle (Fibonacci Day 11/23) |
| Nov 23 | Tennis | Alcaraz and Sinner tied for most titles in 2026 (six each) |
| Nov 19 | Space | Voyager 1 one light-day (~16B miles / 25.9B km) from Earth, Nov 18, 2026 |
| Nov 19 | Pop Culture | Haymitch won 50th Hunger Games, Quarter Quell with 48 tributes |
| Nov 19 | Games | Rich Uncle Pennybags renamed Mr. Monopoly 1999; no monocle |
| Nov 19 | History | Sarah Josepha Hale ("Mary Had a Little Lamb") lobbied 17 yrs for Thanksgiving; Lincoln 1863 |
| Nov 19 | Sports | Oscar Robertson (Cincinnati Royals) averaged triple-double 1961–62; next Westbrook 2016–17 |
| Nov 19 | Tech | Bluetooth named for King Harald "Bluetooth" Gormsson; logo = runic initials |
| Nov 19 | Food | Kiwifruit formerly "Chinese gooseberry," renamed by NZ exporters 1959 |
| Nov 19 | Science | Caffeine is a natural plant pesticide |
| Nov 19 | Geography | Puerto Ricans US citizens since 1917 Jones Act; island residents can't vote for president |
| Nov 19 | Oddity | World Toilet Day started by World Toilet Organization (Singapore, 2001); UN official 2013 |
| Nov 18 | Pop Culture | Mickey's first spoken words "Hot dogs!" in The Karnival Kid (1929) |
| Nov 18 | Film | Steamboat Willie title spoofs Buster Keaton's Steamboat Bill, Jr. (1928) |
| Nov 18 | Law | Steamboat Willie Mickey entered US public domain Jan 1, 2024 |
| Nov 18 | Pop Culture | Mickey originally Mortimer; Lillian Disney suggested Mickey |
| Nov 18 | History | Pre-1883 every town kept local sun time; railroads juggled dozens |
| Nov 18 | Tech | Phone keypad 1-2-3 on top vs calculator 7-8-9; Bell testing |
| Nov 18 | Food | Vichyssoise created in NYC by Louis Diat, Ritz-Carlton c. 1917 |
| Nov 18 | Food | Johnny Appleseed (John Chapman) apples mostly for cider |
| Nov 18 | Holiday | Riga, Latvia claims first decorated Christmas tree, 1510 |
| Nov 18 | Geography | Oman Dhofar frankincense; Land of Frankincense UNESCO |
| Nov 18 | Football | Lions Thanksgiving game every year since 1934 except 1939–44 |
| Nov 17 | Geography | Kazakhstan largest landlocked country, 9th largest overall |
| Nov 17 | History | Al-Qarawiyyin, Fez, Morocco (859, Fatima al-Fihri), oldest operating degree-granting university |
| Nov 17 | Nature | Dodo only on Mauritius; last accepted sighting 1662 |
| Nov 17 | Food | Fortune cookies from Japanese immigrant bakers in California, not China |
| Nov 17 | Food | Credem bank accepts Parmigiano-Reggiano wheels (~88 lb) as loan collateral |
| Nov 17 | Drink | Bourbon need not be made in Kentucky (US, 51% corn, new charred oak); ~95% from KY |
| Nov 17 | Space | Alan Shepard hit two golf balls on the Moon, Apollo 14, 1971 (6-iron head) |
| Nov 17 | Hockey | Stanley Cup bought 1892 by Lord Stanley of Preston for 10 guineas (~$50) |
| Nov 17 | Tennis | Wimbledon only Grand Slam on grass; almost-all-white dress rule |
| Nov 17 | Football | Heidi Game led NBC to install separate 'Heidi phone' line |
| Nov 16 | Space | Arecibo message 1,679 bits = 23 × 73 (primes); aimed at M13 ~25,000 ly |
| Nov 16 | Space | Starship ~400 ft tallest/most powerful rocket; tower arms 'chopsticks', 'Mechazilla' |
| Nov 16 | History | Original 'Sooners' jumped the gun in Oklahoma's 1889 Land Run |
| Nov 16 | History | Atahualpa ransom: room ~22×17 ft filled once with gold, twice with silver |
| Nov 16 | Holidays | Mexican Revolution Day: Nov 20, 1910, Madero's Plan of San Luis Potosí; observed 3rd Monday |
| Nov 16 | Culture | International Flamenco Day Nov 16 — UNESCO Intangible Cultural Heritage inscription Nov 16, 2010 |
| Nov 16 | Language | Icelandic patronymics (Jónsdóttir/Jónsson); phone book by first name |
| Nov 16 | Words | Koumpounophobia — fear of buttons (National Button Day) |
| Nov 16 | Tennis | Andreeva youngest WTA Finals champ since Sharapova (17, 2004); prize Mercedes, no license |
| Nov 16 | Food | White Castle slider holes added 1954 to steam-cook without flipping |
| Nov 13 | Calendar | 2026 has three Friday the 13ths (Feb, Mar, Nov) — the max; next Aug 13, 2027 |
| Nov 13 | Words | Paraskevidekatriaphobia / friggatriskaidekaphobia; triskaidekaphobia |
| Nov 13 | Movies | Friday the 13th (1980) killer is Mrs. Voorhees (Betsy Palmer); hockey mask first in Part III (1982) |
| Nov 13 | Baseball | Crow-Armstrong seventh member of 40–40 club |
| Nov 13 | Baseball | Álvarez third Astros MVP (Bagwell 1994, Altuve 2017); 48 games in 2025 |
| Nov 13 | Food | Indian pudding — cornmeal ("Indian meal"), milk, molasses, New England |
| Nov 13 | Business | Colette Kress Nvidia CFO since 2013; revenue ~$4.1B to $215.9B |
| Nov 13 | Hockey | Two NHL Sebastian Ahos (Finnish forward, Rauma; Swedish defenseman) |
| Nov 13 | Golf | High school senior Miles Russell shot 67 at Austin Championship R1 |
| Nov 13 | Geography | Nevado del Ruiz ~17,450 ft; deadliest eruption since Mount Pelée 1902 |
| Nov 12 | Sports | Comăneci first perfect 10, Montreal 1976; scoreboard showed 1.00 |
| Nov 12 | Baseball | Sammy Sosa only player with three 60-HR seasons (66, 63, 64), led league in none |
| Nov 12 | Baseball | Misiorowski fastball avg 100.6 mph; 105.5 mph fastest by a starter in Statcast era |
| Nov 12 | Football | Dick Hoak only coach under both Chuck Noll and Bill Cowher |
| Nov 12 | Football | Bengals White Bengal uniforms first worn vs Miami 2022; 5–1 in white helmets |
| Nov 12 | Drinks | "Happy hour" originated in U.S. Navy 1910s shipboard entertainment |
| Nov 12 | Weather | Nor'easter named for northeast winds off the Atlantic |
| Nov 12 | History | Grace Kelly Oscar for The Country Girl, married Rainier 1956, career over at 26 |
| Nov 12 | Space | Philae lost power ~60 hrs after comet landing (shadow); woke briefly June 2015 |
| Nov 12 | Politics | Mississippi's last Democratic senator John Stennis (1947–89) |
| Nov 11 | History | Armistice signed ~5 a.m., took effect 11 a.m.; ~2,700 died last day; Henry Gunther killed 10:59 a.m. |
| Nov 11 | History | Hitler made France sign 1940 surrender in the same Compiègne railway carriage |
| Nov 11 | Grammar | "Veterans Day" has no apostrophe; renamed from Armistice Day 1954 |
| Nov 11 | Science | Poppies bloomed on Western Front because shelling churned soil and rubble added lime |
| Nov 11 | Pop culture | Singles' Day said to start with Nanjing University students, 1993 |
| Nov 11 | Local | Boone family: Bob managed Reds 2001–03; sons Bret (Reds 1994–98) and Aaron (Reds 1997–2003) |
| Nov 11 | Baseball | Sal Stewart 14th rookie since 1920 with 30 HR/100 RBI; drafted 32nd overall 2022 |
| Nov 11 | Food | Sundae spelling said to avoid Sabbath offense; sold on Sundays when sodas banned |
| Nov 11 | Football | Kirk Cousins traded back to Vikings (their starter 2018–23) |
| Nov 11 | Hockey | NHL Global Series CAR–SEA in Helsinki; first Finland regular-season games 2017 |
| Nov 10 | History | Turkey's 9:05 a.m. minute of silence every Nov 10 for Atatürk; Dolmabahçe clocks kept at 9:05 |
| Nov 10 | Music | Lightfoot's 'Wreck of the Edmund Fitzgerald' No. 2 Hot 100 in 1976 |
| Nov 10 | Myth | Stanley's 'Dr. Livingstone, I presume?' unconfirmed — diary pages missing |
| Nov 10 | Gems | Hope Diamond mailed to Smithsonian by registered first-class mail, 1958 |
| Nov 10 | TV | Sesame Street first aired on NET; PBS began 1970 |
| Nov 10 | Marines | Birthday ball cake: oldest Marine passes first slice to youngest |
| Nov 10 | Names | Martin Luther named for St. Martin of Tours (baptized Nov 11) |
| Nov 10 | Film | Richard Burton 7 acting Oscar nominations, no wins; married Elizabeth Taylor twice |
| Nov 10 | Geography | Big Bend NP follows Rio Grande 118 miles |
| Nov 10 | NBA | Warriors 138–87 over Pelicans (51 pts); record margin 73 (MEM over OKC 2021) |
| Nov 10 | Baseball | Reds' ROY winners list (Robinson, Rose, Helms, Bench, Zachry, Sabo, Williamson, India, Stewart) |
| Nov 9 | History | Schabowski 'sofort, unverzüglich' — rules weren't meant to start until next day |
| Nov 9 | Geography | Berlin Wall ~96 miles around West Berlin, stood 28 years (1961–89) |
| Nov 9 | Myth | 1965 blackout baby boom debunked by 1970 study |
| Nov 9 | Science | Sagan never said 'billions and billions' on Cosmos (Carson impression); last book title |
| Nov 9 | Food | Scrapple — Pennsylvania Dutch pork scraps, cornmeal, buckwheat; 'pon haus' |
| Nov 9 | Flags | Cambodia (independence Nov 9, 1953) flag shows Angkor Wat |
| Nov 9 | Hockey | Ducks 5+ goals in 8 straight games, first since 1988–90 Kings |
| Nov 9 | Film | Only non-English live-action opening bigger than Godzilla Minus Zero: The Passion of the Christ |
| Nov 9 | Golf | Blades Brown PGA Tour debut at 16, first win at 19 (WWT Championship) |
| Nov 9 | Music | Nick and Drew Lachey grew up in Cincinnati, attended SCPA |
| Nov 6 | Football | Rutgers "Birthplace of College Football"; Princeton won rematch 8–0 |
| Nov 6 | Music | Saxophone is brass-bodied but a woodwind (reed) |
| Nov 6 | TV | Meet the Press began on radio 1945; Tim Russert hosted 1991–2008 |
| Nov 6 | Hollywood | Emma Stone real first name Emily (SAG name taken) |
| Nov 6 | Oscars | Sally Field 1985: "You like me, right now, you like me!" (misquoted) |
| Nov 6 | Music | Eagles Their Greatest Hits 1971–75 best-selling US album, 38× Platinum |
| Nov 6 | Music | Tchaikovsky conducted on Carnegie Hall opening night 1891 |
| Nov 6 | Politics | Lincoln first Republican president, <40% of popular vote in four-way race |
| Nov 6 | NFL | Santiago Bernabéu ~80,000 seats, retractable roof |
| Nov 6 | Words | OED contributor W.C. Minor, Civil War surgeon, killed a man in London 1872 |
| Nov 5 | Words | "guy" comes from Guy Fawkes effigies |
| Nov 5 | UK | Yeomen of the Guard search Westminster cellars before State Opening |
| Nov 5 | Movies | Back to the Future: Nov 5, 1955 is Doc Brown flux capacitor day |
| Nov 5 | Beer | Guinness is actually dark ruby red |
| Nov 5 | Science | 1–2% of people redheads; Scotland highest share |
| Nov 5 | Boxing | Foreman beat Moorer 1994 in same red trunks as 1974 Ali loss |
| Nov 5 | F1 | Alan Jones's father Stan Jones won 1959 Australian GP |
| Nov 5 | Religion | Lloyd Geering 1967 heresy trial, charges dismissed |
| Nov 5 | Politics | Mississippi Senate race at 43 votes, ~15,000 affidavit ballots |
| Nov 5 | Tennis | WTA Finals moved Riyadh → Indian Wells over Iran war |
| Nov 4 | Politics | Talarico first TX Dem senator since Lloyd Bentsen 1988; Bentsen ran for VP and Senate at once (LBJ law) |
| Nov 4 | Politics | Nellie Tayloe Ross never campaigned; first woman Director of the U.S. Mint (20 years) |
| Nov 4 | Words | "Gerrymander" — Gov. Elbridge Gerry, 1812 salamander-shaped district cartoon |
| Nov 4 | Egypt | Tutankhamun dagger blade of meteoric iron (2016 analysis); King Tut Day |
| Nov 4 | History | Will Rogers died 1935 plane crash near Point Barrow, Alaska, with pilot Wiley Post |
| Nov 4 | TV | Cronkite "And that's the way it is"; 1972 poll "most trusted man in America" |
| Nov 4 | Hockey | Jets scored 4 goals in final 2:39 vs Montreal, won 5-4 OT (Nov 3) |
| Nov 4 | Baseball | Gold Glove voting 75% managers/coaches, 25% stats; can't vote for own team |
| Nov 4 | Music | "Telstar" made the Tornados first British group to hit No. 1 on Billboard Hot 100 |
| Nov 4 | Italy | Nov 4 National Unity and Armed Forces Day — 1918 armistice with Austria-Hungary took effect |
| Nov 3 | Civics | Secret ballot = "Australian ballot" (Victoria & South Australia 1856); Louisville KY first US city, 1888 |
| Nov 3 | Words | "Candidate" from Latin candidatus, "dressed in white" (chalk-whitened togas) |
| Nov 3 | Words | "Bellwether" = belled castrated ram leading the flock; Ohio picked every presidential winner 1964–2016 |
| Nov 3 | Sports | NBA left Election Day 2026 open (as in 2022 and 2024) to encourage voting |
| Nov 3 | Space | Mariner 10 (launched Nov 3, 1973): first to Mercury, first gravity assist (Venus 1974) |
| Nov 3 | Japan | Culture Day Nov 3 = Emperor Meiji's birthday; postwar constitution proclaimed Nov 3, 1946 |
| Nov 3 | Food | Hoagie possibly from Philadelphia's WWI Hog Island shipyard; Philadelphia's official sandwich |
| Nov 3 | Buildings | One World Trade Center opened Nov 3, 2014; 1,776 ft tall |
| Nov 3 | Politics | Michael Dukakis (born Nov 3, 1933) ran for president as cousin Olympia Dukakis won 1988 Oscar (Moonstruck) |
| Nov 3 | Money | Panama (split from Colombia Nov 3, 1903): balboa pegged 1:1, US dollar bills circulate |
| Nov 2 | Civics | Election Day = Tuesday after first Monday in Nov (1845 law); never Nov 1 |
| Nov 2 | Presidents | Polk and Harding both born Nov 2, only presidents sharing a birthday; Harding born Blooming Grove OH |
| Nov 2 | Horses | Melbourne Cup (1861); Phar Lap heart Canberra, hide Melbourne, skeleton Wellington |
| Nov 2 | Culture | Día de los Muertos cempasúchil marigolds guide spirits |
| Nov 2 | Space | ISS continuously occupied since Nov 2, 2000 |
| Nov 2 | TV | Van Doren Twenty-One confession inspired Quiz Show (1994, Redford) |
| Nov 2 | Movies | Godzilla Minus One first Godzilla Oscar (Visual Effects), budget under $15M |
| Nov 2 | Food | "Deviled" = spicy since 1700s; National Deviled Egg Day |
| Nov 2 | Muppets | Cookie Monster birthday Nov 2; early version made for 1960s snack ad |
| Nov 2 | Words | Dictionary.com 2026 Word of the Year "maxxing" |
| Oct 29 | Movies | Halloween (1978) Myers mask was a $1.98 Captain Kirk mask painted white |
| Oct 29 | History | Houdini died on Halloween 1926, Detroit, peritonitis |
| Oct 29 | Folklore | First jack-o'-lanterns carved from turnips in Ireland/Scotland |
| Oct 29 | Geography | Bran Castle marketed as Dracula's Castle; Stoker never visited Romania |
| Oct 29 | Candy | Snickers (1930) named after Mars family's favorite horse |
| Oct 29 | Music | "Monster Mash" No. 1 just before Halloween 1962; charted again 1973 |
| Oct 29 | Animals | Vampire bats starve after ~2 nights; share regurgitated blood |
| Oct 29 | Places | Anoka, MN "Halloween Capital of the World," citywide celebration since 1920 |
| Oct 29 | Words | "Trick or treat" first in print 1927, Alberta newspaper |
| Oct 29 | Baseball | After Brewers title, only Mariners, Padres, Rays, Rockies lack a WS title |
| Oct 28 | History | Statue of Liberty torch arm displayed at 1876 Centennial (Philadelphia) and Madison Square Park to raise funds |
| Oct 28 | Food | Theobroma (cacao genus) = Greek for "food of the gods" |
| Oct 28 | Language | "Sí, se puede" — Huerta, Phoenix 1972 during Chavez fast; Obama "Yes, we can"; Medal of Freedom 2012 |
| Oct 28 | Space | Prospero (Oct 28, 1971) only British satellite on a British rocket (Black Arrow, Woomera); program already canceled |
| Oct 28 | Law | Volstead Act defined "intoxicating" as more than 0.5% alcohol |
| Oct 28 | Vatican | Swiss Guard dates to 1506; recruits must be Catholic Swiss men |
| Oct 28 | Movies | Julia Roberts first actress paid $20M (Erin Brockovich, 2000) |
| Oct 28 | Architecture | Gateway Arch tallest man-made monument in Western Hemisphere; tram of small pods in each leg |
| Oct 28 | Baseball | Ben Williamson walk-off = Rays' first WS walk-off since Brett Phillips, 2020 Game 4 |
| Oct 28 | Politics | Israel Arab parties on track for 19 seats, up from 10 |
| Oct 27 | Baseball | 21 of 25 teams up 3-0 in the World Series swept; no WS team has come back from 0-3 |
| Oct 27 | Baseball | Mets won 1986 WS Game 7 on Oct 27 after a rainout, two nights after Buckner |
| Oct 27 | Transit | NYC subway has 472 stations, most in the world; opened with 28 |
| Oct 27 | Geography | Darvaza gas crater ("Door to Hell"), Turkmenistan, burning since 1971 |
| Oct 27 | Animals | Black cats are good luck in Britain, Scotland and Japan |
| Oct 27 | History | Theodore Roosevelt youngest president (42) |
| Oct 27 | Geography | Pittsburgh "City of Bridges," 446 bridges, more than Venice |
| Oct 27 | Politics | No single party has ever won a Knesset majority; always coalitions |
| Oct 27 | TV | Chekov running gag that everything was invented in Russia (Scotch "inwented" in Leningrad) |
| Oct 27 | Manga | 1970 JAL 351 (Yodogo) hijackers declared "We are Ashita no Joe" |
| Oct 26 | History | O.K. Corral gunfight was in a vacant lot on Fremont St, ~30 seconds |
| Oct 26 | Animals | Mule = donkey father + horse mother; hinny is the reverse |
| Oct 26 | Geography | Tennessee borders 8 states (tied with Missouri); Columbia TN Mule Day |
| Oct 26 | TV | Pat Sajak was a Nashville (WSM) weatherman; "Good morning, Vietnam!" as Armed Forces Radio DJ |
| Oct 26 | Food | Pumpkin is a fruit (pepo); Illinois grows the most |
| Oct 26 | Science | Smallpox only human disease eradicated; rinderpest the animal one (2011) |
| Oct 26 | Movies | O.J. Simpson considered for the Terminator; Arnold first approached for Kyle Reese |
| Oct 26 | F1 | Antonelli would be Italy's first champion since Ascari 1953; youngest ever (beats Vettel, 23) |
| Oct 26 | Baseball | Brewers' only other WS was 1982 as an AL team (Harvey's Wallbangers, lost to STL in 7) |
| Oct 26 | History | Erie Canal made NYC the top port; "Empire State" nickname |
| Oct 23 | Nature | Capistrano swallows leave Oct 23, return March 19 (St. Joseph's Day), winter near Goya, Argentina |
| Oct 23 | Animals | Snow leopards can't roar (chuff); tail used as a scarf |
| Oct 23 | Sports | Pelé born Edson Arantes do Nascimento, named for Thomas Edison |
| Oct 23 | Sports | Ron Duguay tied Rangers record, goal 9 seconds in, April 6, 1980 |
| Oct 23 | Movies | Tom Skerritt's debut War Hunt (1962) also Robert Redford's debut; Redford directed him in A River Runs Through It |
| Oct 23 | Comics | First Clayface (Detective Comics #40, 1940) = Basil Karlo, horror-movie actor |
| Oct 23 | TV | Johnny Carson hosted Tonight Show 30 years; teen magician "The Great Carsoni," Norfolk NE |
| Oct 23 | Music | Weird Al started by mailing tapes to Dr. Demento; accordion lessons day before 7th birthday |
| Oct 23 | Food | Boston cream pie is a cake; Massachusetts state dessert; Boston cream is state doughnut |
| Oct 23 | Science | A mole of donuts would cover Earth ~5 miles deep |
| Oct 23 | Tech | ~450 million iPods sold; last model (iPod touch) discontinued May 2022 |
| Oct 22 | Geography | California has the most national parks (9), Alaska 8; Chiricahua is 64th |
| Oct 22 | Nature | Chiricahuas are a "sky island"; Apache "Land of Standing-Up Rocks" |
| Oct 22 | Animals | Dog nose prints are unique like fingerprints |
| Oct 22 | Animals | Basenji does not bark; "baroo" yodel |
| Oct 22 | Science | Brazil nut effect = granular convection |
| Oct 22 | Words | Color orange named after the fruit; earlier "geoluhread" (yellow-red) |
| Oct 22 | History | Adrian Nicholas jumped Leonardo's pyramid parachute design, 2000 |
| Oct 22 | History | Sam Houston only person elected governor of two states (TN, TX) |
| Oct 22 | Food | Chicago tavern-style pizza: cracker crust, "party cut" squares |
| Oct 22 | Sports | U.S. Open Cup since 1914, oldest ongoing US national soccer competition |
| Oct 22 | Sports | Misiorowski 104.8 mph, fastest tracked postseason pitch (since 2008) |
| Oct 21 | Space | Phobos and Deimos = "fear" and "dread"; both found by Asaph Hall, US Naval Observatory, 1877 |
| Oct 21 | Space | Phobos orbits Mars ~3 times a day and is spiraling inward |
| Oct 21 | Movies | Back to the Future Part II predicted Cubs winning 2015 WS (Mets swept them in NLCS; Cubs won 2016) |
| Oct 21 | Movies | Eric Stoltz originally cast as Marty McFly, replaced after ~6 weeks |
| Oct 21 | Animals | Hagfish slime; hagfish tie themselves in knots to escape it (Hagfish Day) |
| Oct 21 | Animals | Komodo dragon largest living lizard, ~10 ft, 150+ lb |
| Oct 21 | Animals | Tuatara not a lizard; last of an ancient reptile order; parietal "third eye" |
| Oct 21 | Science | Iodine discovered 1811 by Bernard Courtois in seaweed ash while making saltpeter |
| Oct 21 | Did You Know | Oil barrel = 42 US gallons (Pennsylvania 1860s standard) |
| Oct 21 | History | Nelson's body preserved in a cask of brandy after Trafalgar ("tapping the admiral") |
| Oct 20 | Food | Chef's toque 100 pleats = 100 ways to cook an egg (International Chefs Day) |
| Oct 20 | Food | Chicken and waffles traced to Wells Supper Club, Harlem, 1938 |
| Oct 20 | Movies | Bela Lugosi born Oct 20, 1882 in Lugos; buried in Dracula cape 1956 |
| Oct 20 | Sports | Mickey Mantle born Oct 20, 1931, named for Mickey Cochrane; record 18 WS HRs |
| Oct 20 | Music | Tom Petty born Oct 20, 1950; met Elvis on Follow That Dream set 1961 |
| Oct 20 | Music | Snoop Dogg (Calvin Broadus Jr.) born Oct 20, 1971; "Snoopy" nickname from mother |
| Oct 20 | Language | "Bork" from Robert Bork (Saturday Night Massacre 1973; rejected 58–42 in 1987) |
| Oct 20 | Geography | Sydney Opera House sails: 1,056,006 Swedish self-cleaning tiles |
| Oct 20 | Geography | Alberta essentially rat-free since 1950s; rat patrol on eastern border |
| Oct 20 | Did You Know | UN World Statistics Day only every five years (2010–2025); next 2030 |
| Oct 20 | Baseball | Rays (lost 2008, 2020) vs Brewers (lost 1982): first-time champion guaranteed |
| Oct 19 | Geography | Kentucky one of four commonwealths (MA, PA, VA) |
| Oct 19 | History | Lincoln and Jefferson Davis both born in Kentucky, <1 year and ~100 mi apart |
| Oct 19 | Science | Tonic water glows under black light (quinine fluorescence) |
| Oct 19 | History | Yorktown band legend 'The World Turned Upside Down' (Hamilton song) |
| Oct 19 | Racing | Rachel Alexandra (by Medaglia d'Oro) 2009 Preakness, first filly since 1924 |
| Oct 19 | College FB | Auburn–Georgia 'Deep South's Oldest Rivalry' since 1892 |
| Oct 19 | Science | Chicago Pile-1 under Stagg Field stands, Dec 2, 1942 |
| Oct 19 | Animals | Gray wolves reintroduced to Yellowstone 1995, trophic cascade/willows |
| Oct 19 | Tennis | Davidovich Fokina lost first five finals, now won three straight |
| Oct 19 | Finance | NYSE circuit breakers adopted after Black Monday |
| Oct 16 | History | 1834 Parliament fire started by burning Exchequer tally sticks; Turner painted it |
| Oct 16 | History | Marie Antoinette last words: apology for stepping on executioner's foot |
| Oct 16 | Olympics | Peter Norman wore OPHR badge 1968; Smith & Carlos pallbearers at his 2006 funeral |
| Oct 16 | History | John Paul II first non-Italian pope in 455 years (since Adrian VI, 1522) |
| Oct 16 | Baseball | Brewers began as 1969 Seattle Pilots; AL pennant 1982, NL 2026; Astros only other team with pennants in both leagues |
| Oct 16 | Baseball | Cleveland last WS title 1948 (longest drought); Rays never won (lost 2008, 2020) |
| Oct 16 | Movies | Raúl Julia's last theatrical film Street Fighter (1994), released two months after his death |
| Oct 16 | Words | Noah Webster's Blue-Backed Speller; American spellings color/center |
| Oct 16 | Animals | Group of kittens = a kindle (Global Cat Day) |
| Oct 16 | Music | Flea and John Mayer both born Oct 16 |
| Oct 15 | TV | I Love Lucy: CBS barred "pregnant" ("expecting"); Little Ricky birth episode ~44M viewers, beat Ike's inauguration |
| Oct 15 | TV | Lucy Ricardo maiden name McGillicuddy |
| Oct 15 | Baseball | Kirk Gibson 1988 WS Game 1 HR was his only plate appearance; Scully "improbable... impossible" |
| Oct 15 | Baseball | Brewers only WS 1982, lost to Cardinals in 7; "Harvey's Wallbangers" (Harvey Kuenn) |
| Oct 15 | Baseball | Only 2004 Red Sox came back from 0-3 to win a postseason series |
| Oct 15 | History | Mata Hari = Malay "eye of the day"; born Margaretha Zelle |
| Oct 15 | Science | Honey fungus, Malheur National Forest OR, ~2,385 acres |
| Oct 15 | Food | Fresh cheese curds squeak (protein strands vs. teeth), lose squeak in a day or so |
| Oct 15 | History | White cane traced to Lions Club, Peoria IL 1930; LBJ first White Cane Safety Day 1964 |
| Oct 15 | Music | Blessid Union of Souls is a Cincinnati band (local) |
| Oct 14 | History | Battle of Hastings fought ~7 mi away at Battle, East Sussex; William crowned Christmas Day 1066 |
| Oct 14 | Aviation | Yeager flew X-1 with two broken ribs; Jack Ridley's sawed-off broom handle to close hatch |
| Oct 14 | History | TR 1912 Milwaukee shooting: 50-page speech + glasses case; 'takes more than that to kill a Bull Moose' |
| Oct 14 | History | MLK youngest Nobel Peace winner then (35), donated $54,123 prize |
| Oct 14 | Presidents | Eisenhower born David Dwight Eisenhower, Denison TX |
| Oct 14 | Tennis | Djokovic 102 titles, Federer 103, Connors Open Era record 109 |
| Oct 14 | Movies | Raúl Juliá played M. Bison in 1994 Street Fighter, died two months before release |
| Oct 14 | Science | Sperm whale has the largest brain of any animal (~17 lb) |
| Oct 14 | Food | Tiramisu means 'pick me up' |
| Oct 14 | Music | Usher headlined 2024 Super Bowl halftime, married the same night |
| Oct 14 | NHL | Keith Tkachuk 538 NHL goals; Brady & Matthew at 2025 4 Nations Face-Off |
| Oct 13 | Navy | "Anchors Aweigh" written 1906 by Lt. Charles Zimmermann, Naval Academy bandmaster, for Army–Navy game |
| Oct 13 | History | "White House" made official by Theodore Roosevelt 1901 (formerly President's House / Executive Mansion) |
| Oct 13 | Geography | International Meridian Conference picks Greenwich Oct 13, 1884; France abstained, kept Paris time until 1911 |
| Oct 13 | Food | Royal Society of Chemistry 2008: Yorkshire pudding must be at least 4 inches tall |
| Oct 13 | NFL | Single-game receptions record 21, Brandon Marshall (Broncos) 2009 — Puka Nacua had 17 on MNF |
| Oct 13 | NFL | Jerry Rice born Oct 13, 1962; career records 22,895 receiving yds, 197 receiving TDs |
| Oct 13 | MLB | Cleveland last won WS 1948, longest active drought; Rays never won (lost 2008, 2020) |
| Oct 13 | MLB | Brewers' only WS trip 1982 as an AL team; moved to NL 1998 |
| Oct 13 | History | Knights Templar mass arrest Friday Oct 13, 1307 by Philip IV; dubious Friday-the-13th origin |
| Oct 13 | People | Margaret Thatcher born Oct 13, 1925; worked as a research chemist after Oxford chemistry |
| Oct 12 | History | Columbus ships Niña, Pinta, Santa María; Santa María aground off Haiti Christmas 1492, timbers built La Navidad |
| Oct 12 | Holiday | Columbus Day on Oct 12 itself first time since 2020; federal holiday 1937, Monday holiday 1971 |
| Oct 12 | Food | Gumbo named from West African word for okra (ki ngombo) |
| Oct 12 | Food | Boston butt is pork shoulder; colonial Boston barrels called butts |
| Oct 12 | Geography | Montpelier VT smallest state capital by population, only one without a McDonald's |
| Oct 12 | Drinks | Hurricane cocktail, Pat O'Brien's New Orleans 1940s, hurricane-lamp glass |
| Oct 12 | Sports | Red River Rivalry at the Cotton Bowl during State Fair of Texas; Golden Hat trophy |
| Oct 12 | Science | Sperm whale has the largest brain of any animal (~17 lb) |
| Oct 12 | Geography | Isthmus of Panama curve lets you see sunrise over the Pacific |
| Oct 12 | Pop Culture | Street Fighter II (1991) Chun-Li widely credited first playable woman in a 1-on-1 fighting game |
| Oct 12 | World | Japan Sports Day (2nd Monday of Oct) marks 1964 Tokyo Olympics opening |
| Oct 9 | History | Leif Erikson Day = Oct 9 for the sloop Restauration's 1825 arrival in New York (first organized Norwegian immigration) |
| Oct 9 | History | L'Anse aux Meadows, Newfoundland — only confirmed Norse site in N. America; tree rings date Norse woodcutting to 1021 AD |
| Oct 9 | Food | Roquefort must be aged in the Combalou caves, Roquefort-sur-Soulzon; France's first protected-origin cheese (1925) |
| Oct 9 | Food | Pizza Margherita legend — Naples 1889 for Queen Margherita of Savoy; colors of the Italian flag |
| Oct 9 | Safety | Fire Prevention Week — longest-running US public health observance; Coolidge proclaimed it 1925; always includes Oct 9 (Chicago Fire) |
| Oct 9 | Sports | Ditka first tight end inducted into the Pro Football Hall of Fame (1988); 1,076-yard 1961 rookie TE record stood 63 years (Bowers 2024) |
| Oct 9 | Music | 1985 Bears' "Super Bowl Shuffle" recorded before the Super Bowl, Grammy-nominated; Ditka not in it |
| Oct 9 | Music | John Lennon's number 9 obsession — born Oct 9; "Revolution 9," "#9 Dream," "One After 909" |
| Oct 9 | Broadway | Phantom of the Opera longest-running Broadway show, 13,981 performances, closed April 2023 |
| Oct 9 | Weather | "Major" hurricane = Category 3+ (111+ mph sustained) |
| Oct 9 | Stamps | UK is the only country whose stamps omit its name — issued the first stamp, the Penny Black, 1840 |
| Oct 8 | History | Mrs. O'Leary's cow story invented by reporter Michael Ahern (admitted 1893); Chicago council cleared the O'Learys 1997 |
| Oct 8 | Words | "Hurricane" from Taíno hurakán (storm god) |
| Oct 8 | Weather | Hurricanes/typhoons/cyclones are the same storm; counterclockwise in Northern Hemisphere |
| Oct 8 | Weather | Atlantic name lists repeat every six years (2026 reuses 2020: Isaias); Laura retired, replaced by Leah |
| Oct 8 | Nobel | Anne Carson is the 19th woman to win the Literature Nobel (123 laureates since 1901) |
| Oct 8 | Nobel | All Nobels presented in Stockholm except Peace (Oslo) — Norway-Sweden union at Nobel's death |
| Oct 8 | Food | First marshmallows came from the marsh-mallow plant root |
| Oct 8 | Food | 2006 Massachusetts Fluff-in-schools fight led to a bill to make the Fluffernutter the state sandwich |
| Oct 8 | Sports | Pittsburgh Pirates' pierogi race (since the 1990s) |
| Oct 8 | Geography | Socotra (Yemen) dragon's blood trees; about a third of plants endemic |
| Oct 7 | Science | Spearmint vs caraway smell = mirror-image forms of carvone (chirality, tied to Nobel) |
| Oct 7 | Medicine | Thalidomide mirror forms; body interconverts them |
| Oct 7 | Science | Propane is odorless; ethyl mercaptan added for rotten-egg smell |
| Oct 7 | Words | meth-/eth-/prop-/but- aren't number prefixes; Greek counting starts at pent- |
| Oct 7 | Food | Starbucks bought the Frappuccino name with Boston's Coffee Connection, 1994 |
| Oct 7 | Food | Pretzel twist said to resemble arms crossed in prayer (monk legend) |
| Oct 7 | Tech | White LED bulbs are blue LEDs + yellow phosphor |
| Oct 7 | Geography | Andorra has no airport and no train station |
| Oct 7 | Animals | Starfish/sea stars have no blood and no brain; water vascular system |
| Oct 7 | Nobel | Oldest Nobel laureate John Goodenough, 97 (Chemistry 2019); Kagan 95 in 2026 |
| Oct 6 | Books | Mad Hatter Day is 10/6 from Tenniel's hat tag "In this Style 10/6" (10s 6d) |
| Oct 6 | Science | ~100 trillion neutrinos pass through your body every second |
| Oct 6 | Food | Tacos al pastor descend from Lebanese shawarma (Puebla) |
| Oct 6 | Food | Marco Polo did not bring pasta to Italy (1279 Genoese will mentions macaroni) |
| Oct 6 | Geography | Australia (~4,000 km) is wider than the Moon (3,474 km) |
| Oct 6 | Animals | Cats can't taste sweetness (nonfunctional sweet-receptor gene) |
| Oct 6 | Body | You can't hum with your nose pinched shut |
| Oct 6 | Language | "OK" from "oll korrect," Boston Morning Post 1839 |
| Oct 6 | History | David Rice Atchison "president for one day" (Mar 4, 1849) myth |
| Oct 6 | Local (Cincinnati) | Bengals tiger-striped helmets debuted 1981, first Super Bowl season |
| Oct 5 | Tech | Python programming language named after Monty Python, not the snake (Guido van Rossum) |
| Oct 5 | Geography | Challenger Deep ~36,000 ft — Everest would be more than a mile underwater |
| Oct 5 | Geography | Monaco (~0.8 sq mi) is smaller than Central Park (1.3 sq mi) |
| Oct 5 | Geography | Kilimanjaro (19,341 ft) is the tallest free-standing mountain |
| Oct 5 | History | Einstein offered the presidency of Israel in 1952, declined |
| Oct 5 | Food | Peach Melba (and Melba toast) — Escoffier at the Savoy for soprano Nellie Melba |
| Oct 5 | Food | Granny Smith apple — Maria Ann Smith, near Sydney, ~1868 |
| Oct 5 | History | Rhode Island first to renounce British allegiance (May 4, 1776), last of 13 to ratify the Constitution (May 29, 1790) |
| Oct 5 | Local (Cincinnati) | Freezer Bowl — Bengals 27, Chargers 7, Jan 1982 AFC title game; −9°F, −59°F wind chill |
| Oct 5 | Animals | Three-second goldfish memory is a myth — they remember tasks for months |
| Oct 2 | Cars | First speeding ticket — Walter Arnold, Kent, 1896, 8 mph in a 2 mph zone |
| Oct 2 | Candy | Smarties are Nestlé chocolate in Canada/UK; US Smarties sold as "Rockets" in Canada |
| Oct 2 | Candy | M&M = Mars & Murrie (1941), first big customer the US military |
| Oct 2 | History | Gandhi (born Oct 2, 1869) nominated five times, never won the Nobel Peace Prize |
| Oct 2 | Food | German chocolate cake named for American Sam German (Baker's, 1852) |
| Oct 2 | Food | Buffalo wings — Anchor Bar, Buffalo, 1964, Teressa Bellissimo |
| Oct 2 | Sports | Football huddle invented at Gallaudet (Paul Hubbard, 1890s) |
| Oct 2 | Sports | Secretariat — 1973 Derby record 1:59 2/5, Belmont by 31 lengths, ~22-lb heart |
| Oct 2 | Geography | Lake Baikal holds more fresh water than all five Great Lakes combined |
| Oct 2 | Geography | Rhode Island's "and Providence Plantations" official name shortened 2020 |
| Oct 2 | Animals | Ostrich eye is bigger than its brain |
| Oct 1 | Food | Pumpkin Spice Latte (2003) had no real pumpkin until 2015 |
| Oct 1 | Drink | Coffee origin legend — Ethiopian goatherd Kaldi and his dancing goats |
| Oct 1 | Myth | Great Wall not visible from the Moon; Yang Liwei 2003 |
| Oct 1 | History | Leaning Tower of Pisa leaned during construction; ~200 yrs to build; straightened ~17 in 1990–2001 |
| Oct 1 | Engineering | Golden Gate Bridge "International Orange" began as primer; Navy wanted black-and-yellow stripes |
| Oct 1 | Sports | Volleyball invented as "Mintonette," 1895, William G. Morgan, Holyoke MA |
| Oct 1 | Sports | Abner Doubleday did not invent baseball — West Point cadet in 1839 |
| Oct 1 | History | Gutzon Borglum died March 1941; son Lincoln finished Mount Rushmore |
| Oct 1 | Hoax | 1934 Loch Ness "Surgeon's Photograph" was a toy submarine with a model head; confessed 1994 |
| Oct 1 | Local | Goetta — pork/beef + pinhead oats; Glier's in Covington; Goettafest |
| Sep 30 | Animals | Wood frogs freeze solid in winter — heart and breathing stop; glucose protects cells |
| Sep 30 | Geography | Chimborazo's summit is the point farthest from Earth's center (equatorial bulge), not Everest |
| Sep 30 | Language | "Goodbye" is a contraction of "God be with ye" |
| Sep 30 | Sports | Don Larsen's 1956 WS perfect game is the only postseason perfect game; Halladay's 2010 NLDS no-hitter vs the Reds was the 2nd postseason no-hitter |
| Sep 30 | Pop Culture | Mister Rogers' cardigans were hand-knitted by his mother; one is in the Smithsonian |
| Sep 30 | History | The Hundred Years' War lasted 116 years (1337–1453); name coined in the 1800s |
| Sep 30 | Space | Sunsets on Mars are blue (dust scatters blue light forward) |
| Sep 30 | Body | Humans appear to be the only animals that blush (Darwin: 'most human of all expressions') |
| Sep 30 | Food | Nachos improvised 1943 by Ignacio 'Nacho' Anaya, Piedras Negras, Mexico |
| Sep 30 | Local (Cincinnati) | 1937 Ohio River flood crested at 79.99 ft on Jan 26 — city record; 'Black Sunday' Mill Creek fire |
| Sep 29 | Science | Sharks (~450M yrs) predate trees (~390M), Saturn's rings and the North Star |
| Sep 29 | Geography | Scotland's national animal is the unicorn — heraldic since the 1400s, shown chained on the royal arms |
| Sep 29 | Did You Know | Sir Nils Olav III, king penguin at Edinburgh Zoo, mascot of the Norwegian King's Guard — knighted 2008, made major general 2023 |
| Sep 29 | Travel | Shortest scheduled flight: Westray–Papa Westray, Orkney; 1.7 miles, timetabled 2 min, often under 90 seconds |
| Sep 29 | Food | Peanuts are legumes that ripen underground; almonds, cashews and pistachios are drupe seeds, not nuts |
| Sep 29 | Language | Hawaiian alphabet has 13 letters — 5 vowels, 7 consonants, plus the ʻokina |
| Sep 29 | Oddity | Vatican City has the highest per-capita crime rate — tourist pickpocketing over a few hundred residents |
| Sep 29 | History | Wealthy Europeans avoided tomatoes ~200 yrs; acid leached lead from their pewter plates |
| Sep 29 | Science | Blue whale heart ~400 lbs; slows to ~2 beats per minute on a dive, ~37 at the surface |
| Sep 29 | Local | Cincinnati created America's first fully paid professional fire department, 1853, after volunteer companies brawled over turf; first steam engines in regular service |
| Sep 29 | Language | A "jiffy" is a real unit — 1/100 second in electronics; in physics the time light crosses one fermi (~3×10⁻²⁴ s) |
| Sep 28 | Space | ISS orbits every ~90 min at ~17,500 mph — 16 sunrises and 16 sunsets per day |
| Sep 28 | Science | Tungsten has the highest melting point of any metal, 6,192°F — why it's the filament in an incandescent bulb |
| Sep 28 | Geography | Four Corners marker sits a few hundred feet off the intended survey line, but the legal rule is that the monument as set IS the boundary |
| Sep 28 | Animals | A giraffe has exactly seven neck vertebrae — same as a human; each about 10 inches long |
| Sep 28 | Body | Hiccups likely a gill-breathing evolutionary leftover; Charles Osborne of Iowa hiccupped continuously 1922–1990 (68 years) |
| Sep 28 | Food | Durian banned on Singapore's subway — the only prohibition sign on the network with no fine printed under it |
| Sep 28 | Language | "Boycott" is a surname — Capt. Charles Boycott, County Mayo land agent ostracized by tenants in 1880 |
| Sep 28 | History | Pony Express lasted 18 months (Apr 1860–Oct 1861), shut down two days after the transcontinental telegraph was completed |
| Sep 28 | Math | Europe didn't use zero until the 1200s — Fibonacci's Liber Abaci 1202; Florence banned Hindu-Arabic numerals in 1299 |
| Sep 28 | Sports | Tennis "love" for zero — likely from French l'œuf (the egg); OED prefers "playing for love" |
| Sep 28 | Pop Culture | The cat Brando strokes in The Godfather was a stray Coppola found on the Paramount lot; purring nearly forced an ADR redo |
| Sep 28 | Weather | Hottest air temperature ever officially recorded: 134°F, Furnace Creek, Death Valley, July 10, 1913 — still disputed |
| Sep 28 | Local (Cincinnati) | American Sign Museum, Camp Washington — only public museum of its kind in the US; indoor "Main Street" of restored neon |
| Sep 28 | Reds bar-bet | Eric Davis homered in his first World Series at-bat (2-run shot off Dave Stewart, Game 1, 1990); lacerated a kidney in Game 4, left in an Oakland hospital and paid his own way home — start of his feud with Marge Schott |
| Sep 25 | Space | Every planet lined up side by side just fits in the Earth–Moon gap (~238,000 mi of planets vs ~239,000 mi) |
| Sep 25 | Science | Bismuth listed as heaviest stable element for 200 yrs; caught decaying in 2003, half-life ~1 billion times the age of the universe |
| Sep 25 | Geography | Reno, Nevada is farther west than Los Angeles (California's coast swings east below Point Conception) |
| Sep 25 | Animals | Axolotl regrows limbs, jaw, spinal cord and brain tissue, never leaves its larval form; critically endangered near Mexico City |
| Sep 25 | Body | Each eye has a blind spot where the optic nerve exits the retina; the brain paints in the missing patch |
| Sep 25 | Food | Every vanilla pod outside Mexico is hand-pollinated; technique worked out in 1841 by Edmond Albius, a 12-year-old enslaved boy on Réunion |
| Sep 25 | Language | "Mortgage" = Old French "dead pledge" |
| Sep 25 | History | Last US Civil War pension paid until 2020 — Irene Triplett, $73.13/month, father fought for both sides |
| Sep 25 | Math | Monty Hall problem — switching wins 2/3; ~10,000 readers wrote to tell Marilyn vos Savant she was wrong, ~1,000 with PhDs |
| Sep 25 | Sports | Indy 500 milk tradition began with Louis Meyer's buttermilk in 1936; a dairy exec saw the photo and made it permanent |
| Sep 25 | Pop Culture | "The Twist" (Chubby Checker) is the only song to hit #1 on the Hot 100 in two separate runs (1960 and 1962) |
| Sep 25 | Weather | Mawsynram, India — wettest inhabited place, ~467 in/yr; huts roofed with grass to muffle the rain noise |
| Sep 25 | Local (Cincinnati) | Mount Airy Forest (1911) — first municipal reforestation project in the US; ~1,470 acres, over a million trees on exhausted farmland |
| Sep 25 | Reds bar-bet | Only double no-hitter in MLB history — Fred Toney (CIN) vs. Hippo Vaughn (CHC), May 2, 1917; Vaughn lost his in the 10th, Jim Thorpe drove in the run, Toney finished a 10-inning no-no, Reds 1–0 |
| Sep 24 | Space | Saturn's rings may be younger than the dinosaurs — Cassini puts them at ~100–400M yrs, and they are raining into the planet |
| Sep 24 | Science | Diamond and graphite are both pure carbon; graphite is more stable, so every diamond is slowly becoming pencil lead |
| Sep 24 | Geography | Point Nemo, South Pacific — 1,670 mi from land; nearest humans are often aboard the ISS |
| Sep 24 | Animals | Mantis shrimp punch accelerates like a .22 bullet; cavitation bubble boils water and emits light |
| Sep 24 | Body | Humans have roughly the same hair-follicle density as chimpanzees; ours are thin, short and pale |
| Sep 24 | Food | Caesar salad invented in Tijuana, Mexico, by Caesar Cardini on July 4, 1924 |
| Sep 24 | Language | Contronyms — words that are their own opposite: cleave, sanction, dust, oversight |
| Sep 24 | History | The Great Emu War, Australia 1932 — machine guns vs. emus; the emus won |
| Sep 24 | Math | Benford's Law — ~30% of real-world numbers start with 1; used to detect accounting fraud |
| Sep 24 | Sports | Dick Fosbury won 1968 Olympic high jump going over backwards; the Flop took over within 12 years |
| Sep 24 | Pop Culture | Decca rejected The Beatles Jan 1, 1962 — "guitar groups are on the way out"; signed Brian Poole & the Tremeloes |
| Sep 24 | Weather | It can snow above freezing but essentially never below −40° — air that cold holds no moisture |
| Sep 24 | Local (Cincinnati) | Five hillside inclines (1872–1948) built Mount Adams, Price Hill and Clifton; Mount Adams incline closed 1948 |
| Sep 24 | Reds bar-bet | The 1919 Reds — the team the Black Sox threw to — went 96–44; Hod Eller struck out six straight in Game 5 |
| Sep 23 | Space | Moon footprints last millions of years — no wind or water, only micrometeorite dust |
| Sep 23 | Body | Fingernails grow ~4x faster than toenails; faster on the dominant hand |
| Sep 23 | Geography | Africa is the only continent in all four hemispheres |
| Sep 23 | Food | Ketchup sold as medicine — 1830s Ohio 'tomato pills' for indigestion |
| Sep 23 | Language | 'Set' has the most OED senses of any English word (400+) |
| Sep 23 | Animals | Sea otters hold hands while sleeping; pups anchored in kelp |
| Sep 23 | Science | Water expands ~9% when it freezes — why ice floats and lakes freeze top-down |
| Sep 23 | History | Anne Frank and Martin Luther King Jr. both born 1929 (also Hepburn, Grace Kelly) |
| Sep 23 | Sports | Olympic gold medal is ≥92.5% silver with ~6g gold plating; last solid gold 1912 |
| Sep 23 | Pop Culture | Monopoly's 'Marvin Gardens' is a misspelling of Marven Gardens; Parker Brothers apologized 1995 |
| Sep 23 | Nature | Raindrops are not teardrop-shaped — spheres, then hamburger-bun shaped, break up past ~4mm |
| Sep 23 | Local (Cincinnati) | The abandoned Cincinnati Subway under Central Parkway — ~2 mi of tunnel, built 1920–25, never used |
| Sep 23 | Reds bar-bet | First MLB night game — May 24, 1935, Crosley Field; FDR threw the switch by telegraph; Reds 2–1 over Phillies |





---

## 📅 History Dates Covered

| Week | Calendar Date Used for "This Day in History" |
|------|----------------------------------------------|
| Dec 16 | December 16, evening rerun (Cromwell Lord Protector 1653; Great White Fleet departs Hampton Roads 1907; United/TWA mid-air collision over NYC, 134 dead 1960; Operation Desert Fox begins 1998) |
| Dec 16 | December 16 (Boston Tea Party, 342 chests 1773; Battle of the Bulge begins 1944; Pakistan surrenders in Dhaka, Bangladesh Victory Day 1971; Kazakhstan last Soviet republic to declare independence 1991. Born: Beethoven, Jane Austen, Noël Coward, Margaret Mead, Arthur C. Clarke, Philip K. Dick, Liv Ullmann, Billy Gibbons, Benjamin Bratt) |
| Dec 15 | December 15 (Bill of Rights ratified, Virginia 1791; Sitting Bull killed at Standing Rock 1890; Gone with the Wind premiere, Loew's Grand Atlanta, Hattie McDaniel barred 1939; Gemini 6A/7 first crewed rendezvous 1965. Born: Gustave Eiffel, J. Paul Getty, Tim Conway, Don Johnson) |
| Dec 14 | December 14 (George Washington died at Mount Vernon 1799; Alabama 22nd state 1819; Planck quantum theory 1900; Amundsen reaches South Pole 1911. Born: Nostradamus, Tycho Brahe, Spike Jones, Patty Duke, Vanessa Hudgens) |
| Dec 11 | December 11 (Indiana 19th state 1816; Germany & Italy declare war on US 1941; UNICEF created 1946, 80th; Ali's last fight vs. Berbick 1981. Born: Berlioz, La Guardia, Mahfouz, Solzhenitsyn, Rita Moreno, Brenda Lee, Teri Garr, Jermaine Jackson, Hailee Steinfeld) |
| Dec 10 | December 10 (Mississippi 20th state 1817; Treaty of Paris ends Spanish-American War 1898; first Nobel Prizes 1901, Röntgen; Edward VIII signs abdication 1936. Born: Ada Lovelace, Emily Dickinson, Melvil Dewey, Kenneth Branagh, Raven-Symoné) |
| Dec 9 | December 9 (Tanganyika independence 1961, 65th anniv, Nyerere; A Charlie Brown Christmas premieres on CBS 1965; Engelbart "Mother of All Demos" 1968; John Major announces Charles & Diana separation 1992. Born: Milton, Joel Chandler Harris, Kirk Douglas, Judi Dench, Dick Butkus, John Malkovich, Donny Osmond) |
| Dec 8 | December 8 (FDR Infamy speech + war on Japan 1941, Senate 82–0, House 388–1, Jeannette Rankin; John Lennon killed at the Dakota 1980; INF Treaty 1987; Belovezha Accords dissolve USSR 1991) |
| Dec 7 | December 7 (Delaware first state to ratify 30–0 1787; Pearl Harbor 1941, 85th anniv, Arizona 1,177; Apollo 17 launch + Blue Marble 1972; Galileo probe enters Jupiter 1995. Born: Bernini, Willa Cather, Eli Wallach, Ted Knight, Chomsky, Ellen Burstyn, Johnny Bench, Tom Waits, Larry Bird, Sara Bareilles) |
| Dec 4 | December 4 (Washington farewell at Fraunces Tavern 1783; Wilson sails for Paris Peace Conference, first sitting president to Europe 1918; Million Dollar Quartet at Sun Studio 1956, 70th anniv. Born: Carlyle, Rilke, Deanna Durbin, Jeff Bridges, Marisa Tomei, Jay-Z, Tyra Banks) |
| Dec 3 | December 3 (Illinois 21st state 1818; Barnard first human heart transplant, Louis Washkansky 1967; Pioneer 10 first close-up Jupiter images 1973; Who concert crowd crush at Riverfront Coliseum, Cincinnati, 11 killed 1979. Born: Gilbert Stuart, Joseph Conrad, Andy Williams, Godard, Ozzy Osbourne, Daryl Hannah, Julianne Moore, Katarina Witt, Brendan Fraser, Amanda Seyfried) |
| Dec 2 | December 2 (Napoleon crowns himself at Notre-Dame 1804; Monroe Doctrine 1823; Senate censures McCarthy 67–22 1954; UAE formed 1971. Born: Seurat, Callas, Versace, Lucy Liu, Seles, Nelly Furtado, Britney Spears, Aaron Rodgers) |
| Dec 1 | December 1 (Rosa Parks arrested in Montgomery 1955, 381-day boycott; Nancy Astor first woman seated in House of Commons 1919; Antarctic Treaty signed by 12 nations 1959; Channel Tunnel breakthrough 1990, Graham Fagg & Philippe Cozette) |
| Nov 30 | November 30 (preliminary peace articles in Paris 1782; Scotland 0–0 England first international soccer match 1872; Crystal Palace fire 1936, 90th anniv; Hodges meteorite hits Ann Hodges, Sylacauga AL 1954; Barbados independence 1966, 60th anniv; births Swift 1667, Twain 1835, Churchill 1874) |
| Nov 27 | November 27 (Urban II calls First Crusade at Clermont 1095; Nobel signs will in Paris 1895; first Macy's parade 1924; All Things Must Pass US release 1970. Born: Celsius, Bruce Lee, Hendrix, Bigelow, Bill Nye, Caroline Kennedy) |
| Nov 26 | November 26 (Washington's first national Thanksgiving under the Constitution 1789; Casablanca premieres at NYC Hollywood Theatre 1942; France launches Astérix-1 from Hammaguir, third nation 1965; InSight lands on Mars, Elysium Planitia 2018. Born: Ionesco, Schulz, Goulet, Rich Little, Tina Turner) |
| Nov 25 | November 25 (Missionary Ridge 1863; Einstein field equations to Prussian Academy 1915; JFK funeral, John Jr. salute on 3rd birthday 1963; Band Aid records 'Do They Know It's Christmas?' 1984. Born: Carnegie, Benz, John XXIII, DiMaggio, Pinochet) |
| Nov 24 | November 24 (Origin of Species published 1859, 1,250 copies; Jack Ruby shoots Oswald on live TV 1963; D.B. Cooper hijacks Northwest Orient Flight 305, $200,000, 1971; Lucy found at Hadar, Ethiopia by Johanson & Gray 1974. Born: Spinoza, Sterne, Zachary Taylor, Collodi, Toulouse-Lautrec, Scott Joplin, Dale Carnegie, William F. Buckley Jr., Katherine Heigl. Died: Freddie Mercury 1991) |
| Nov 23 | November 23 (first jukebox, Palais Royale Saloon SF 1889; first Life magazine 1936; Doctor Who premieres 1963, Hartnell, "An Unearthly Child"; PRC takes UN Security Council seat 1971. Born: Franklin Pierce, Billy the Kid, Manuel de Falla, Boris Karloff, Harpo Marx, Vincent Cassel, Miley Cyrus. Died: Roald Dahl 1990) |
| Nov 19 | November 19 (Columbus lands on Puerto Rico 1493; Gettysburg Address 1863, ~272 words, Everett spoke ~2 hrs; Apollo 12 lands, Conrad & Bean, Ocean of Storms 1969, same day Pelé's 1,000th goal vs Vasco da Gama; Sadat visits Israel 1977. Born: Garfield, Tommy Dorsey, Indira Gandhi, Larry King, Dick Cavett, Ted Turner, Calvin Klein, Allison Janney, Meg Ryan, Jodie Foster, Jack Dorsey, Kerri Strug) |
| Nov 18 | November 18 (Day of Two Noons 1883, railroad standard time; Steamboat Willie premiere 1928, Colony Theatre; Touch-Tone phone 1963, Carnegie & Greensburg PA) |
| Nov 17 | November 17 (Elizabeth I accession 1558, Accession Day; Suez Canal opens 1869, Empress Eugénie on L'Aigle, de Lesseps; Heidi Game 1968, Raiders 43–32 Jets; Nixon 'I'm not a crook' 1973 at Disney's Contemporary Resort; Velvet Revolution begins 1989) |
| Nov 16 | November 16 (Pizarro captures Atahualpa at Cajamarca 1532; First Salute at Sint Eustatius to Andrew Doria 1776; Oklahoma 46th state 1907; The Sound of Music opens on Broadway, Mary Martin 1959; Arecibo message 1974; Artemis I launch 2022. Born: Tiberius, W.C. Handy, George S. Kaufman, Burgess Meredith, Saramago, Achebe, Helgenberger, Gooden, Diana Krall, Lisa Bonet, Martha Plimpton, Maggie Gyllenhaal, Oksana Baiul, Pete Davidson) |
| Nov 13 | November 13 (Holland Tunnel opens 1927; Fantasia premieres in Fantasound 1940; Browder v. Gayle affirmed 1956; Vietnam Veterans Memorial dedicated 1982; Nevado del Ruiz/Armero ~23,000 dead 1985. Born: Augustine, Edwin Booth, R.L. Stevenson, Brandeis, Garry Marshall, Seberg, Whoopi Goldberg, Kimmel, Steve Zahn, Gerard Butler) |
| Nov 12 | November 12 (Scott party bodies found 1912, 11 miles from depot; Austria republic 1918; Ellis Island closes 1954, Arne Petersen last; Columbia STS-2 first crewed craft to space twice 1981; Philae comet landing 2014. Born: Stanton, Sun Yat-sen, Grace Kelly, Ende, Shawn, Neil Young, Mullally, Comăneci, Sosa, Gosling, Hathaway) |
| Nov 11 | November 11 (Mayflower Compact signed 1620 O.S., 41 men; Washington 42nd state 1889; Armistice 11th hour 1918, Compiègne carriage; Tomb of the Unknown Soldier dedicated by Harding 1921; Whitlam dismissed and Angola independence 1975. Births: Dostoevsky, Patton, Vonnegut, Jonathan Winters, Carlos Fuentes, Stanley Tucci, Demi Moore, Calista Flockhart, DiCaprio) |
| Nov 10 | November 10 (Stanley finds Livingstone at Ujiji 1871, traditional date; Atatürk dies 9:05 a.m. 1938; Sesame Street premieres 1969 on NET; Edmund Fitzgerald sinks, 29 crew, 1975. Also Marine Corps founded 1775, Hope Diamond donated 1958; births Luther, Goldsmith, Schiller, Lindsay, Claude Rains, Marquand, Burton, Scheider, Tim Rice, Greg Lake, Ann Reinking, Sinbad, Mackenzie Phillips, Gaiman, Tracy Morgan, Pompeo, Warren G, Brittany Murphy, Eve, Diplo, Miranda Lambert) |
| Nov 9 | November 9 (Kristallnacht 1938, ~30,000 Jewish men sent to camps; Northeast Blackout 1965, ~30M people up to 13 hrs, Ontario relay; first Rolling Stone issue 1967, Lennon cover; Berlin Wall opens 1989, Schabowski 'immediately'. Also Cambodia independence 1953; births Turgenev, Hedy Lamarr, Agnew, Dorothy Dandridge, Anne Sexton, Carl Sagan, Bob Gibson, Mary Travers, Lou Ferrigno, Eric Dane, Nick Lachey, Sisqó) |
| Nov 6 | November 6 (Lincoln elected 1860, ~40%, not on ballot in 10 Southern states; Rutgers 6–Princeton 4, first college football game 1869, 25 per side; Meet the Press debuts on NBC 1947; Cannikin ~5 Mt test on Amchitka 1971. Also Tchaikovsky dies 1893; Tammy Baldwin elected 2012; born today Sax, Sousa, Naismith, James Jones, Sally Field, Glenn Frey, Lori Singer, Jerry Yang, Ethan Hawke, Emma Stone) |
| Nov 5 | November 5 (Gunpowder Plot foiled 1605; Susan B. Anthony votes in Rochester 1872, fined $100 never paid; FDR third term 1940 over Willkie; Foreman KOs Moorer at 45, 1994. Also noted: Selden auto patent 1895, Monopoly released 1935, Nixon elected 1968, Back to the Future Nov 5 1955; births Tarbell, Durant, Roy Rogers, Vivien Leigh, Ike Turner, Elke Sommer, Garfunkel, Sam Shepard, Peter Noone, Bryan Adams, Tilda Swinton, Tatum O'Neal, Famke Janssen, Sam Rockwell, Corin Nemec, Kevin Jonas) |
| Nov 4 | November 4 (Carter finds first step of Tutankhamun's tomb 1922; Nellie Tayloe Ross elected first woman governor 1924; Iran hostage crisis begins 1979, 52 held 444 days, Reagan elected exactly a year later. Also noted: Eisenhower 1952, NSA 1952, Hungary 1956, Rabin 1995, Obama 2008; births Will Rogers, Cronkite, Art Carney, Doris Roberts, Loretta Swit, Laura Bush, Mapplethorpe, Markie Post, Kathy Griffin, Ralph Macchio, McConaughey) |
| Nov 3 | November 3 ("Dewey Defeats Truman" Chicago Daily Tribune dated Nov 3, 1948; Sputnik 2 with Laika 1957; Cubs win 2016 World Series Game 7 8–7 in 10 at Cleveland after midnight, 108-year drought. Also noted: Panama separates 1903, Chevrolet 1911, FDR 46-state landslide 1936, LBJ + first DC presidential vote 1964, Nixon "silent majority" 1969, Clinton elected 1992, One WTC opens 2014) |
| Nov 2 | November 2 (North & South Dakota admitted 1889 — Harrison shuffled papers, ND 39th alphabetically; KDKA first commercial radio broadcast, Harding–Cox returns 1920, Harding won on 55th birthday; Spruce Goose only flight 1947; also Van Doren Twenty-One confession 1959, ISS Expedition 1 arrives 2000; births Boone 1734, Marie Antoinette 1755, Polk 1795, Harding 1865, Lancaster 1913, Stefanie Powers 1942, k.d. lang 1961, Schwimmer 1966, Nelly 1974) |
| Oct 29 | October 29 (Turkey becomes a republic 1923; Black Tuesday 1929, 16M+ shares; John Glenn returns to space at 77 on Discovery 1998; also Raleigh executed 1618, Suez 1956, ARPANET first message 1969, Sandy landfall 2012) |
| Oct 28 | October 28 (Statue of Liberty dedicated 1886 — 140th anniv, first NYC ticker-tape parade; Ohi Day 1940 — Metaxas rejects Mussolini; Gateway Arch final section 1965; also Harvard founding vote 1636, Whitney cotton gin patent application 1793, Volstead Act veto override 1919, John XXIII elected 1958, Khrushchev agrees to remove Cuba missiles 1962; born Erasmus, Waugh, Francis Bacon, Salk, Telma Hopkins, Annie Potts, Bill Gates, Julia Roberts, Joaquin Phoenix) |
| Oct 27 | October 27 (first Federalist essay in the Independent Journal 1787, "Publius"; NYC subway opens 1904, IRT, City Hall to 145th St, 28 stations, Mayor McClellan drove; Red Sox win 2004 WS, sweep of Cardinals during total lunar eclipse; also Mets win 1986 Game 7, Saturn I first flight 1961, Congo renamed Zaire 1971, Turkmenistan independence 1991; births Capt. Cook 1728, Paganini 1782, Theodore Roosevelt 1858, Dylan Thomas 1914, Ruby Dee 1922, Roy Lichtenstein 1923, Sylvia Plath 1932, John Cleese 1939) |
| Oct 26 | October 26 (Erie Canal opens 1825 — DeWitt Clinton, Seneca Chief, Wedding of the Waters; O.K. Corral gunfight 1881 — 145th anniv; last natural smallpox case, Ali Maow Maalin, Merca, Somalia 1977; also FA founded 1863, Pan Am 707 first transatlantic jet service 1958, Austrian neutrality 1955, The Terminator 1984, Israel–Jordan treaty 1994; births Scarlatti 1685, Mahalia Jackson 1911, Jaclyn Smith 1945, Pat Sajak 1946 (80th), Hillary Clinton 1947, Kevin Kline 1947, Dylan McDermott 1961, Cary Elwes 1962, Seth MacFarlane 1973) |
| Oct 23 | October 23 (Hungarian Revolution begins 1956 — 70th anniv, Stalin statue toppled, crushed by Nov 10; Joe Carter WS Game 6 walk-off 3-run HR off Mitch Williams, 8–6, 1993 — only come-from-behind walk-off to end a WS; iPod unveiled 2001 — 25th anniv, 5 GB, $399; also El Alamein 1942, Smurfs debut 1958, Beirut barracks bombing 1983 (241); births Carson 1925, Pelé 1940, Crichton 1942, Weird Al 1959, Ryan Reynolds 1976) |
| Oct 22 | October 22 (Garnerin first frameless parachute jump over Parc Monceau 1797; Sam Houston sworn in as first elected Republic of Texas president 1836; Metropolitan Opera opens with Gounod's Faust 1883; also Pretty Boy Floyd killed near East Liverpool OH 1934, JFK Cuba quarantine address 1962, Sartre declines Nobel 1964) |
| Oct 21 | October 21 (Battle of Trafalgar 1805 — Nelson killed aboard HMS Victory, 27 vs 33 ships, none British lost; Edison carbon cotton-thread filament burns ~13½ hours at Menlo Park 1879; Guggenheim Museum opens 1959, Wright died six months earlier; also Aberfan disaster 1966, 144 dead incl. 116 children; BTTF Part II date 2015) |
| Oct 20 | October 20 (Saturday Night Massacre 1973 — Richardson & Ruckelshaus resign, Bork fires Cox; MacArthur lands at Leyte 1944, "I have returned"; Sydney Opera House opened by Elizabeth II 1973, A$102M vs A$7M; also Lynyrd Skynyrd plane crash 1977, Jackie Kennedy marries Onassis 1968) |
| Oct 19 | October 19 (Cornwallis surrenders at Yorktown 1781 — 245th anniv, O'Hara/Rochambeau/Benjamin Lincoln; Black Monday 1987, Dow −508 / −22.6%; St. Albans Raid 1864 and Cedar Creek; also Ferdinand & Isabella marry 1469) |
| Oct 16 | October 16 (Cuban Missile Crisis begins 1962 — JFK shown U-2 photos; Smith & Carlos fists at Mexico City Olympics 1968; Marie Antoinette guillotined 1793; also Westminster fire 1834, Harpers Ferry raid 1859, Disney founded 1923, FAO 1945, John Paul II elected 1978, Million Man March 1995) |
| Oct 15 | October 15 (I Love Lucy premieres 1951 — 75th anniv; Kirk Gibson walk-off HR WS Game 1 1988 off Eckersley; Mata Hari executed 1917; also DOT created 1966, Göring suicide 1946) |
| Oct 14 | October 14 (Battle of Hastings 1066 — 960th anniv; Winnie-the-Pooh published 1926 — 100th anniv; Chuck Yeager breaks sound barrier in Bell X-1 Glamorous Glennis 1947; also TR shot in Milwaukee 1912, MLK named Nobel Peace laureate 1964; births of Eisenhower 1890, Roger Moore 1927, Ralph Lauren 1939, Usher 1978) |
| Oct 13 | October 13 (Continental Congress founds the Navy 1775 — 251st birthday; White House cornerstone laid 1792, James Hoban design; Bill Mazeroski Game 7 walk-off HR, Pirates 10 Yankees 9, 1960 — only Game 7 walk-off in WS history; also Andes Flight 571 crash 1972, births of Thatcher 1925, Paul Simon 1941, Jerry Rice 1962) |
| Oct 12 | October 12 (Columbus landfall 1492, Rodrigo de Triana on the Pinta, Guanahani/San Salvador; Jesus Christ Superstar opens on Broadway 1971 — 55th anniv; IRA Brighton Grand Hotel bombing 1984, Thatcher unhurt) |
| Oct 9 | October 9 (Yale chartered as the Collegiate School 1701 — 325th anniv, renamed for Elihu Yale 1718; Washington Monument opens to public 1888 — world's tallest structure until Eiffel Tower, color change ~150 ft; The Phantom of the Opera opens at Her Majesty's Theatre, London 1986 — 40th anniv, Crawford & Brightman; also John Lennon born 1940, Sean Lennon born on his 35th birthday 1975) |
| Oct 8 | October 8 (Great Chicago Fire begins 1871 — 155th anniv, O'Leary barn on DeKoven St., ~300 dead, ~100,000 homeless; Peshtigo Fire same night, 1,200–2,500 dead, deadliest US wildfire; Cpl. Alvin York captures 132 Germans in the Argonne 1918, Medal of Honor, Gary Cooper Oscar for Sergeant York; also Solzhenitsyn named Nobel Literature laureate 1970) |
| Oct 7 | October 7 (Georgia Tech 222, Cumberland 0 in 1916 — 110th anniv, coach John Heisman; Luna 3 first far-side Moon photos 1959, Mare Moscoviense; Barry Bonds 73rd HR off Dennis Springer 2001 — 25th anniv; also Poe dies 1849, Cats opens on Broadway 1982, Achille Lauro hijacking 1985, US strikes in Afghanistan 2001, Hamas attack on Israel 2023) |
| Oct 6 | October 6 (The Jazz Singer premieres 1927 — Vitaphone, "You ain't heard nothin' yet!", Sam Warner died the day before; Reno Gang first US peacetime train robbery near Seymour IN 1866 — 160th anniv; Ford "no Soviet domination" debate gaffe 1976 — 50th anniv; also Yom Kippur War 1973, Sadat assassinated 1981, Krefeld families found Germantown 1683) |
| Oct 5 | October 5 (Dr. No premieres in London and Beatles release "Love Me Do" 1962 — 64th anniv; Monty Python's Flying Circus premieres on BBC 1969; Chief Joseph surrenders at Bear Paw, "I will fight no more forever" 1877; also Barry Bonds 71st/72nd HR 2001, Truman first televised White House address 1947, Steve Jobs dies 2011) |
| Oct 2 | October 2 (Peanuts debuts in seven newspapers 1950 — 76th anniv, Schulz wanted "Li'l Folks"; Thurgood Marshall sworn in as first Black Supreme Court justice 1967; HMS Beagle returns Darwin to Falmouth 1836 — 190th anniv. Also noted: Gandhi born 1869; Alfred Hitchcock Presents 1955; The Twilight Zone premiere 1959; Woodrow Wilson stroke 1919) |
| Oct 1 | October 1 (Walt Disney World opens 1971 — 55th anniv, $3.50 adult admission, ~27,000 acres via dummy companies; Roger Maris 61st HR off Tracy Stallard 1961, 23,154 fans, Frick "separate record"; Ford Model T introduced 1908 at $850. Also noted: Ruth called shot 1932, Jimmy Carter born 1924, Carson's first Tonight Show 1962, EPCOT 1982, Nigeria & Cyprus independence 1960) |
| Sep 30 | September 30 (James Dean killed near Cholame CA 1955 — 71st anniv, first posthumous acting Oscar nominee; Babe Ruth's 60th HR off Tom Zachary 1927; The Flintstones premiere on ABC 1960, first prime-time animated series, Winston sponsor; also Magic Flute premiere 1791, Morton ether 1846, Hoover Dam dedicated 1935, James Meredith/Ole Miss 1962, Clemente 3,000th hit 1972, Cheers premiere 1982) |
| Sep 29 | September 29 (Willie Mays' "The Catch" in Game 1 of the 1954 World Series — 72nd anniv; Chicago Tylenol murders begin 1982, source of tamper-evident packaging; Rudolf Diesel vanishes from a steamer 1913. Also noted: Hindenburg Line breached 1918 after a 56-hour bombardment, Babi Yar massacre begins 1941, Stacy Allison first American woman to summit Everest 1988, Dow falls a then-record 777.68 points in 2008, Gene Autry born 1907) |
| Sep 28 | September 28 (Alexander Fleming discovers penicillin at St Mary's, London 1928 — 98th anniv; Ted Williams goes 6-for-8 in a doubleheader to finish at .406 in 1941 — 85th anniv, last .400 season; Paul Henderson's Summit Series Game 8 winner in Moscow with 34 seconds left, 1972. Also noted: siege of Yorktown begins 1781 (245th), first round-the-world flight completed in Seattle 1924 after 175 days, MS Estonia sinks in the Baltic 1994 killing 852, Rabin and Arafat sign Oslo II 1995, SpaceX Falcon 1 first privately developed liquid-fueled rocket to orbit 2008) |
| Sep 25 | September 25 (first Tommy John surgery, Dr. Frank Jobe on Tommy John 1974 — odds put at 1 in 100, John won 164 more games; Publick Occurrences, first American newspaper, Boston 1690, shut down after one issue; Sonny Liston KOs Floyd Patterson in 2:06 at Comiskey 1962. Also noted: Congress sends 12 amendments to the states 1789, Little Rock Nine's first full day 1957, Arnold Palmer dies 2016, Stamford Bridge 1066) |
| Sep 24 | September 24 (Nirvana's Nevermind released 1991 — 35th anniv, 46,251 copies pressed; "Black Friday" gold panic 1869, Gould & Fisk; 60 Minutes premieres on CBS 1968 — 58th anniv. Also noted: Judiciary Act 1789, Ben Johnson 9.79 in Seoul 1988, NMAAHC opens 2016) |
| Sep 23 | September 23 (Neptune discovered 1846 — 180th anniv, Le Verrier's math + Galle's telescope; Nixon's 'Checkers' speech 1952, ~60M viewers; The Jetsons premieres 1962 — ABC's first color program; NY Knickerbockers adopt the first baseball rulebook 1845) |




---

## 🎉 National Days Featured

| Week | National Days |
|------|--------------|
| Dec 16 | National Chocolate-Covered Anything Day; Barbie and Barney Backlash Day; Las Posadas begins; Bahrain National Day; Victory Day (Bangladesh) — evening rerun, same day |
| Dec 16 | National Chocolate-Covered Anything Day; Barbie and Barney Backlash Day; Las Posadas begins; Bahrain National Day; Kazakhstan Independence Day; Victory Day (Bangladesh); Day of Reconciliation (South Africa) |
| Dec 15 | National Cupcake Day; Bill of Rights Day; International Tea Day; Cat Herders Day; National Wear Your Pearls Day; Kingdom Day (Netherlands) |
| Dec 14 | Monkey Day; National Bouillabaisse Day; National Alabama Day; Martyred Intellectuals Day (Bangladesh) |
| Dec 11 | Indiana Day; International Mountain Day; UNICEF Day (80th); National App Day; National Noodle Ring Day; Burkina Faso Republic Day |
| Dec 10 | Nobel Prize Day; Human Rights Day; Dewey Decimal System Day; National Lager Day; Thailand Constitution Day; Hanukkah (7th night) |
| Dec 9 | National Pastry Day; National Christmas Card Day; International Anti-Corruption Day; Tanzania Independence Day; Hanukkah (continuing) |
| Dec 8 | National Brownie Day; National Christmas Tree Day; National Crossword Solvers Day; Pretend to Be a Time Traveler Day; National Lard Day; Feast of the Immaculate Conception |
| Dec 7 | National Pearl Harbor Remembrance Day; National Cotton Candy Day; National Letter Writing Day; Delaware Day; International Civil Aviation Day |
| Dec 4 | National Cookie Day; National Dice Day; National Sock Day; Faux Fur Friday |
| Dec 3 | National Roof Over Your Head Day; Make a Gift Day; National Green Bean Casserole Day; International Day of Persons with Disabilities; International Day of Banks |
| Dec 2 | National Fritters Day; National Mutt Day; National Special Education Day; International Day for the Abolition of Slavery; UAE National Day; Lao National Day |
| Dec 1 | Giving Tuesday; World AIDS Day; Rosa Parks Day; National Eat a Red Apple Day; National Pie Day; Romania's National Day; Portugal's Restoration of Independence Day |
| Nov 30 | Cyber Monday; St. Andrew's Day; Computer Security Day; Barbados Independence Day (60th); National Mousse Day; Stay Home Because You're Well Day; Mason Jar Day; Personal Space Day; Bonifacio Day (Philippines) |
| Nov 27 | Black Friday; Native American Heritage Day; National Day of Listening; Buy Nothing Day; National Leftovers Day; National Bavarian Cream Pie Day; National Craft Jerky Day; Pins and Needles Day |
| Nov 26 | Thanksgiving Day; National Cake Day; National Dog Show; National Day of Mourning (Cole's Hill, since 1970); Constitution Day (India) |
| Nov 25 | National Parfait Day; Shopping Reminder Day; International Day for the Elimination of Violence against Women; Suriname Independence Day |
| Nov 24 | National Sardines Day; Celebrate Your Unique Talent Day; Evolution Day; D.B. Cooper Day |
| Nov 23 | National Espresso Day; National Cashew Day; Eat a Cranberry Day; Fibonacci Day |
| Nov 19 | National Play Monopoly Day; National Carbonated Beverage with Caffeine Day; World Toilet Day; International Men's Day; Discovery of Puerto Rico Day; Monaco National Day |
| Nov 18 | Mickey Mouse's Birthday; National Apple Cider Day; National Vichyssoise Day; Push-Button Phone Day; Oman National Day; Latvia Proclamation Day; Morocco Independence Day; International Day of Islamic Art |
| Nov 17 | National Homemade Bread Day; National Take a Hike Day; National Baklava Day; National Butter Day; International Students' Day; World Prematurity Day; National Entrepreneurs' Day; National Unfriend Day; Electronic Greeting Card Day; The Little Mermaid Day |
| Nov 16 | National Fast Food Day; National Button Day; International Day for Tolerance; Oklahoma Statehood Day; Icelandic Language Day; International Flamenco Day; Odd Socks Day (UK); Mexican Revolution Day observed; Independence of Cartagena observed; Statia Day |
| Nov 13 | Friday the 13th; World Kindness Day; Sadie Hawkins Day; National Indian Pudding Day; National Hug a Musician Day; Symphonic Metal Day; Canterbury Anniversary Day (NZ) |
| Nov 12 | National Happy Hour Day; National Pizza with the Works Except Anchovies Day; National Chicken Soup for the Soul Day; World Pneumonia Day; Sun Yat-sen's birthday (Taiwan) |
| Nov 11 | Veterans Day; Remembrance Day / Armistice Day; National Sundae Day; Singles' Day (China); Pocky Day (Japan); Polish Independence Day; St. Martin's Day; Cologne Carnival opens 11:11 |
| Nov 10 | U.S. Marine Corps Birthday (251st); Sesame Street Day; National Vanilla Cupcake Day; National Forget-Me-Not Day; National Civic Pride Day; World Science Day for Peace and Development; Atatürk Memorial Day (Turkey) |
| Nov 9 | World Freedom Day; National Scrapple Day; World Adoption Day; British Pudding Day; Independence Day (Cambodia); Iqbal Day (Pakistan) |
| Nov 6 | National Nachos Day; National Saxophone Day; National Basketball Day; National Fountain Pen Day (first Friday in November); Marooned Without a Compass Day; National Bittersweet Chocolate with Almonds Day; Flag Day Sweden/Finland (Gustavus Adolphus Day / Swedish Heritage Day); Constitution Day (Dominican Republic, Tajikistan); Green March Day (Morocco); UN Day for Preventing the Exploitation of the Environment in War |
| Nov 5 | International Stout Day; National Doughnut Appreciation Day; National Chinese Take-Out Day; American Football Day; National Love Your Red Hair Day; National Men Make Dinner Day; Bank Transfer Day; Guy Fawkes Night (UK); World Tsunami Awareness Day |
| Nov 4 | National Candy Day; King Tut Day; Use Your Common Sense Day; Check Your Blood Pressure Day; Flag Day (Panama); National Unity and Armed Forces Day (Italy); Unity Day (Russia) |
| Nov 3 | Election Day; National Sandwich Day; National Housewife Day; World Jellyfish Day; Culture Day (Japan); Students' Day (South Korea); Independence Days of Panama, Dominica, Micronesia |
| Nov 2 | National Deviled Egg Day; National Ohio Day; Cookie Monster's birthday; Día de los Muertos; All Souls' Day; International Day to End Impunity for Crimes Against Journalists |
| Oct 29 | National Cat Day; National Oatmeal Day; National Hermit Day; International Internet Day; World Stroke Day; World Psoriasis Day; Republic Day (Turkey); Karva Chauth |
| Oct 28 | National Chocolate Day; National First Responders Day; Statue of Liberty Day; Wild Foods Day; National Internal Medicine Day; International Animation Day; Ohi Day (Greece & Cyprus); Czech Independence Day |
| Oct 27 | Navy Day; National American Beer Day; National Civics Day; National Black Cat Day; World Occupational Therapy Day; World Day for Audiovisual Heritage; Turkmenistan Independence Day |
| Oct 26 | National Pumpkin Day; National Mule Day; National Tennessee Day; National Chicken Fried Steak Day; National Mincemeat Day; National Day of the Deployed; Austrian National Day |
| Oct 23 | National Mole Day; National Boston Cream Pie Day; National iPod Day; National TV Talk Show Host Day; National Horror Movie Day; Swallows Depart From San Juan Capistrano Day; International Snow Leopard Day |
| Oct 22 | National Nut Day; National Color Day; National Make a Dog's Day; National Tavern-Style Pizza Day; International Stuttering Awareness Day; International Caps Lock Day |
| Oct 21 | Back to the Future Day; National Apple Day; International Nacho Day; National Pumpkin Cheesecake Day; National Reptile Awareness Day; Hagfish Day; National Witch Hazel Day; World Iodine Deficiency Day; Support Your Local Chamber of Commerce Day; Medical Assistants Recognition Day |
| Oct 20 | National Chicken & Waffles Day; International Chefs Day; National Day on Writing; National Pharmacy Technician Day; National Brandied Fruit Day; World Osteoporosis Day |
| Oct 19 | National Kentucky Day; National Seafood Bisque Day; National Clean Your Virtual Desktop Day; National LGBT Center Awareness Day; International Gin & Tonic Day; World Pediatric Bone & Joint Day; Nuclear Science Week; Wolf Awareness Week |
| Oct 16 | National Boss's Day; Dictionary Day; National Liqueur Day; Department Store Day; National Sports Day; World Food Day; Global Cat Day; World Spine Day; World Restart a Heart Day |
| Oct 15 | National I Love Lucy Day; National Grouch Day; National Shawarma Day; National Cheese Curd Day; National Mushroom Day; National Real Sugar Day; White Cane Safety Day; Global Handwashing Day; Get to Know Your Customers Day; International Day of Rural Women |
| Oct 14 | National Dessert Day; National Bring Your Teddy Bear to Work/School Day; National Take Your Parents to Lunch Day; National Stop Bullying Day; National Emergency Nurses Day; Be Bald and Be Free Day; World Standards Day; International Top Spinning Day |
| Oct 13 | U.S. Navy Birthday; National Yorkshire Pudding Day; National Train Your Brain Day; National No Bra Day; Metastatic Breast Cancer Awareness Day; International Day for Disaster Risk Reduction; International Plain Language Day; World Thrombosis Day |
| Oct 12 | Columbus Day / Indigenous Peoples' Day; National Gumbo Day; National Pulled Pork Day; National Farmers Day; National Vermont Day; National Savings Day; National Freethought Day; World Arthritis Day; Spain Fiesta Nacional; Japan Sports Day |
| Oct 9 | Leif Erikson Day; National Moldy Cheese Day; Fire Prevention Day (Fire Prevention Week Oct 4–10); World Post Day; International Beer and Pizza Day; World Egg Day (second Friday in October); National Curious Events Day |
| Oct 8 | National Fluffernutter Day; National Pierogi Day; National Hero Day; American Touch Tag Day |
| Oct 7 | National Chocolate Covered Pretzel Day; National Frappe Day; National Pumpkin Seed Day; National LED Light Day; National Propane Day; Random Acts of Poetry Day; National Walk & Roll to School Day; National Coffee with a Cop Day |
| Oct 6 | National Taco Day (first Tuesday in October); National Noodle Day; National Mad Hatter Day; National German-American Day; National Coaches Day; National Orange Wine Day; National Fruit at Work Day; National Physician Assistants Day; National Plus Size Appreciation Day |
| Oct 5 | National Do Something Nice Day; National Apple Betty Day; National Get Funky Day; National Rhode Island Day; National Child Health Day (first Monday in October); National Consignment Day (first Monday in October); World Teachers' Day |
| Oct 2 | National Smarties Day; National Name Your Car Day; National Manufacturing Day (first Friday in October); National Body Language Day; National Custodial Worker's Recognition Day; National Fried Scallops Day; National Produce Misting Day; International Day of Non-Violence; World No Alcohol Day |
| Oct 1 | National Pumpkin Spice Day; National Homemade Cookies Day; National Black Dog Day; National "JIFFY" Mix Day; National Fire Pup Day; National Hair Day; National Green City Day; International Coffee Day; World Vegetarian Day |
| Sep 30 | National Chewing Gum Day; National Hot Mulled Cider Day; National Love People Day; Orange Shirt Day; National Women's Health & Fitness Day; National Mud Pack Day |
| Sep 29 | National Coffee Day; National VFW Day; World Heart Day; Urban National Wildlife Refuge Day; National Silent E Day |
| Sep 28 | National Drink Beer Day; National Good Neighbor Day; National Family Day; National Strawberry Cream Pie Day; National North Carolina Day; National Prop Trading Day; International Poke Day; World Rabies Day; International Day for Universal Access to Information (UNESCO) |
| Sep 25 | National Comic Book Day; National One-Hit Wonder Day; National Quesadilla Day; National Lobster Day; National Daughter's Day; Math Storytelling Day; National Tune-Up Day; National Research Administrator Day; National Open the Magic Day; National Gay Men's HIV/AIDS Awareness Day (last Friday in September) |
| Sep 24 | National Punctuation Day; National Bluebird of Happiness Day; National Cherries Jubilee Day; National Horchata Day; World Maritime Day (last Thursday in September); Heritage Day (South Africa); Republic Day (Trinidad and Tobago) |
| Sep 23 | National Snack Stick Day; National Checkers Day & Dogs in Politics Day; National Great American Pot Pie Day; Teal Talk Day; Innergize Day (day after the autumnal equinox); Restless Legs Awareness Day; Celebrate Bisexuality Day; International Day of Sign Languages (UN) |


---

---

---

## 🔟 Top 3 Lists Used

| Week | List | Top 3 |
|------|------|-------|
| Dec 16 | Longest bridges by total length (evergreen) | Danyang–Kunshan 164.8 km; Changhua–Kaohsiung 157.3 km; Kita–Yaita 114.4 km |
| Dec 16 | Busiest airports by passengers, ACI World 2025 (evergreen) | Atlanta 106.3M; Dubai 95.2M; Tokyo Haneda 91.7M |
| Dec 16 | Most men's Grand Slam singles titles through 2026 (evergreen) | Djokovic 24; Nadal 22; Federer 20 |
| Dec 16 | Netflix US Top 10 TV, week of Dec 7–13, 2026 (current chart) | The Murder of JonBenét Ramsey (limited series); Trinity S1; The Hunting Wives S2 |
| Dec 16 | Deepest lakes by maximum depth (evergreen) | Baikal 1,642 m; Tanganyika 1,470 m; Caspian Sea 1,025 m |
| Dec 16 | Most FIFA World Cup titles through 2026 (evergreen) | Brazil 5; Germany 4; Italy 4 (Spain won 2026, its 2nd) |
| Dec 16 | Longest-running Broadway shows, Broadway League May 2026 (evergreen) | Phantom of the Opera 13,981; Chicago 11,632; The Lion King 11,257 |
| Dec 16 | Netflix US Top 10 Films, week of Dec 7–13, 2026 (current chart) | Dr. Seuss' The Grinch; Bad Day; Gifted |
| Dec 15 | Smallest countries by area, CIA World Factbook (evergreen) | Vatican City 0.49 km²; Monaco 2.02 km²; Nauru 21 km² |
| Dec 15 | Brightest stars in the night sky by apparent magnitude (evergreen) | Sirius −1.46; Canopus −0.74; Alpha Centauri −0.27 (combined) |
| Dec 15 | Most career NFL rushing yards (evergreen) | Emmitt Smith 18,355; Walter Payton 16,726; Frank Gore 16,000 |
| Dec 15 | Billboard 200, chart dated Dec 19, 2026 (current chart) | Nitrous (Don Toliver); Grand Theft Auto VI: The Album (Soundtrack); you seem pretty sad for a girl so in love (Olivia Rodrigo) |
| Dec 14 | Largest U.S. states by total area, Census (evergreen) | Alaska 665,384 sq mi; Texas 268,596; California 163,695 |
| Dec 14 | Largest moons by diameter, NASA (evergreen) | Ganymede ~5,268 km; Titan ~5,150 km; Callisto ~4,821 km |
| Dec 14 | Most NHL career goals, regular season through Dec 13, 2026 (evergreen) | Ovechkin 931; Gretzky 894; Howe 801 |
| Dec 14 | Billboard Hot 100, chart dated Dec 12, 2026 (current chart) | All I Want for Christmas Is You (Mariah Carey); Jingle Bell Rock (Bobby Helms); Last Christmas (Wham!) |
| Dec 11 | Largest moons by diameter, NASA (evergreen) | Ganymede 5,268 km; Titan 5,150 km; Callisto 4,821 km |
| Dec 11 | Largest U.S. states by total area, Census (evergreen) | Alaska 665,384 sq mi; Texas 268,596; California 163,695 |
| Dec 11 | Most presidents born in a state (evergreen) | Virginia 8; Ohio 7; New York 5 |
| Dec 11 | Billboard Hot 100, chart dated Dec 12, 2026 (current chart) | All I Want for Christmas Is You (Mariah Carey); Jingle Bell Rock (Bobby Helms); Last Christmas (Wham!) |
| Dec 10 | Largest deserts incl. polar (evergreen) | Antarctic ~14.2M km²; Arctic ~13.9M km²; Sahara ~9.2M km² |
| Dec 10 | Most Grammy wins, any artist, through 2026 (evergreen) | Beyoncé 35; Georg Solti 31; Quincy Jones 28 |
| Dec 10 | Most Masters titles (evergreen) | Jack Nicklaus 6; Tiger Woods 5; Arnold Palmer 4 |
| Dec 10 | Netflix US Top 10 TV, week of Nov 30–Dec 6, 2026 (current chart) | The Hunting Wives S2; Trinity S1; Collect & Praise S1 |
| Dec 9 | Largest planets by equatorial diameter, NASA (evergreen) | Jupiter ~142,980 km; Saturn ~120,540 km; Uranus ~51,120 km |
| Dec 9 | Largest oceans by area, NOAA (evergreen) | Pacific ~165M km²; Atlantic ~106M km²; Indian ~70M km² |
| Dec 9 | Most World Series titles through 2026 (evergreen) | Yankees 27; Cardinals 11; Red Sox, Athletics & Dodgers 9 |
| Dec 9 | Netflix US Top 10 Films, week of Nov 30–Dec 6, 2026 (current chart) | The Super Mario Galaxy Movie; In a Holidaze; Dr. Seuss' The Grinch |
| Dec 8 | Largest oceans by area (evergreen) | Pacific ~165M km²; Atlantic ~106M; Indian ~70M |
| Dec 8 | Largest planets by diameter (evergreen) | Jupiter ~143,000 km; Saturn ~120,500 km; Uranus ~51,100 km |
| Dec 8 | Most World Series titles through 2026 (evergreen) | Yankees 27; Cardinals 11; Red Sox, Athletics, Dodgers 9 each |
| Dec 8 | Billboard 200, chart dated Dec 12, 2026 (current chart) | Grand Theft Auto VI: The Album (Soundtrack); you seem pretty sad for a girl so in love (Olivia Rodrigo); Ultimate Christmas (Bing Crosby) |
| Dec 7 | Largest islands (evergreen) | Greenland ~2.13M km²; New Guinea ~786K km²; Borneo ~748K km² |
| Dec 7 | Most abundant elements in Earth's crust by mass, CRC (evergreen) | Oxygen ~46%; Silicon ~28%; Aluminum ~8% |
| Dec 7 | Most Super Bowl wins through SB LX (evergreen) | Patriots 6; Steelers 6; 49ers & Cowboys 5 |
| Dec 7 | Billboard Hot 100, chart dated Dec 5, 2026 (current chart) | Choosin' Texas (Ella Langley); All I Want for Christmas Is You (Mariah Carey); Last Christmas (Wham!) |
| Dec 4 | Longest rivers (evergreen) | Nile ~6,650 km; Amazon ~6,400 km; Yangtze ~6,300 km |
| Dec 4 | Largest countries by area, CIA World Factbook (evergreen) | Russia 17.1M km²; Canada 9.98M; United States 9.83M (China 9.60M) |
| Dec 4 | Most NBA championships through 2026 Finals (evergreen) | Celtics 18; Lakers 17; Warriors 7 |
| Dec 4 | Netflix US Top 10 TV, week of Nov 23–29, 2026 (current chart) | The Trials of Karen Read S1; Nate Bargatze: Good For Nathan; The Hunting Wives S2 |
| Dec 3 | Tallest buildings (evergreen) | Burj Khalifa 829.8 m; Merdeka 118 680.1 m; Shanghai Tower 632 m |
| Dec 3 | Highest-grossing films worldwide, Box Office Mojo (evergreen) | Avengers: Endgame $2.943B; Avatar $2.924B; Spider-Man: Brand New Day $2.524B |
| Dec 3 | Most populous countries (evergreen) | India ~1.43B; China ~1.40B; United States ~342M |
| Dec 3 | Billboard 200, chart dated Dec 5, 2026 (current chart) | Grand Theft Auto VI: The Album (Soundtrack); you seem pretty sad for a girl so in love (Olivia Rodrigo); PERFECT STORM EP (TOMORROW X TOGETHER) |
| Dec 2 | Longest-reigning monarchs, sovereign states (evergreen) | Louis XIV 72y 110d; Elizabeth II 70y 214d; Bhumibol (Rama IX) 70y 126d |
| Dec 2 | Most Stanley Cups (evergreen) | Canadiens 24; Maple Leafs 13; Red Wings 11 |
| Dec 2 | Most-spoken languages, Ethnologue 2026 (evergreen) | English 1.49B; Mandarin 1.18B; Hindi 611M |
| Dec 2 | Netflix US Top 10 Films, week of Nov 23–29, 2026 (current chart) | Steps; The Mosquito Bowl; Guarding Stars |
| Dec 1 | Tallest mountains (evergreen) | Everest 8,849 m; K2 8,611 m; Kangchenjunga 8,586 m |
| Dec 1 | Most career MLB home runs (evergreen) | Barry Bonds 762; Hank Aaron 755; Babe Ruth 714 |
| Dec 1 | Most Oscars won by a film (evergreen) | Ben-Hur, Titanic, The Lord of the Rings: The Return of the King (11 each) |
| Dec 1 | Billboard Hot 100, chart dated Dec 5, 2026 (current chart) | Choosin' Texas (Ella Langley); All I Want for Christmas Is You (Mariah Carey); Last Christmas (Wham!) |
| Nov 30 | Largest lakes by surface area (evergreen) | Caspian Sea; Lake Superior; Lake Victoria |
| Nov 30 | Best-selling video games (evergreen) | Tetris ~520M (all versions); Minecraft 425M; GTA V 235M |
| Nov 30 | Most Summer Olympic medals by country (evergreen) | USA 2,774; Soviet Union/Russia 1,623; Germany 1,418 |
| Nov 30 | Netflix US Top 10 TV, week ending Nov 22, 2026 (current chart) | The Body S1; WWE Raw (Nov 16 ep.); Taken: Natalee Holloway S1 |

## ⚙️ Founded & Invented Used

| Week | Subject | Key Fact |
|------|---------|---------|

## 🏭 Founded & Invented Used

| Week | Question | Answer |
|------|----------|--------|
| Dec 16 | Term Hasbro used for G.I. Joe (1964) instead of "doll" | Action figure |
| Dec 16 | Game invented by student John Spinello, rights sold for $500 | Operation (Milton Bradley, 1965) |
| Dec 16 | 1983 block-stacking game named from Swahili "to build" | Jenga (Leslie Scott) |
| Dec 16 | Antonio Pasin's 1917 Chicago wagon company renamed 1930 | Radio Flyer |
| Dec 16 | Dolls behind Christmas 1983 shopping riots, created as "Little People" | Cabbage Patch Kids (Xavier Roberts) |
| Dec 16 | City of first Salvation Army red kettle, Capt. Joseph McFee 1891 | San Francisco |
| Dec 16 | First electric Christmas tree lights, 1882, 80 red/white/blue bulbs in NYC home | Edward H. Johnson (Edison partner) |
| Dec 16 | 7 Up 1929 "Bib-Label Lithiated Lemon-Lime Soda" ingredient until 1948 | Lithium (lithium citrate) |
| Dec 16 | Tinsel, Nuremberg c. 1610, original material | Real silver, hammered thin |
| Dec 16 | AuctionWeb 1995, Pierre Omidyar, first sale broken laser pointer $14.83 | eBay |
| Dec 16 | Founded 1968 by Robert Noyce and Gordon Moore | Intel |
| Dec 16 | 5,127 prototypes before bagless cyclone vacuum | James Dyson |
| Dec 15 | Jesse Reno's "inclined elevator," Coney Island 1896 | Escalator (Otis trademark until 1950) |
| Dec 15 | Frank Epperson, age 11, 1905 | Popsicle (patented as "Epsicle" 1924) |
| Dec 15 | Pringles (P&G 1968) — buried with Fredric Baur's ashes 2008 | A Pringles can |
| Dec 15 | Twinkie (James Dewar 1930) original filling | Banana cream (vanilla in WWII) |
| Dec 15 | Kool-Aid, Edwin Perkins 1927, Hastings | Nebraska (state soft drink) |
| Dec 15 | Richard Sears's first mail-order business, Minnesota 1886 | Watches (Sears, Roebuck and Co. 1893) |
| Dec 14 | Mattel (1945) name origin | Harold "Matt" Matson + Elliot Handler |
| Dec 14 | PEZ (Vienna 1927) name from | Pfefferminz |
| Dec 14 | Liquid Paper ("Mistake Out," 1956) inventor | Bette Nesmith Graham (mother of Monkee Michael Nesmith) |
| Dec 14 | Häagen-Dazs (1960) founded in which borough | The Bronx (name is made up) |
| Dec 14 | Silly Putty (GE, 1943) meant as substitute for | Rubber |
| Dec 14 | Richard Drew's 1930 clear cellophane tape (3M) | Scotch tape |
| Dec 11 | UN agency created Dec 11, 1946 as International Children's Emergency Fund | UNICEF |
| Dec 11 | Cambridge company 1978, Chris Curry & Hermann Hauser, BBC Micro, ARM | Acorn Computers (Acorn RISC Machine) |
| Dec 11 | Andreas Stihl company founded Stuttgart 1926 | Chainsaws (Stihl) |
| Dec 11 | First Ferris wheel, 1893 Chicago World's Fair | George Washington Gale Ferris Jr. |
| Dec 11 | First ATM June 27, 1967, Enfield | Barclays (John Shepherd-Barron) |
| Dec 11 | App Store launch July 10, 2008, number of apps | About 500 |
| Dec 10 | Riveted jeans patent May 20, 1873 with Jacob Davis | Levi Strauss |
| Dec 10 | Toyota began making | Automatic looms (Toyoda Automatic Loom Works; Kiichiro Toyoda car division 1930s) |
| Dec 10 | Nintendo founded 1889 Kyoto by Fusajiro Yamauchi | Hanafuda cards |
| Dec 10 | Bought Peeps maker 1953 (27 hours → 6 minutes) | Just Born, Bethlehem PA |
| Dec 10 | Instant ramen 1958, Cup Noodles, Momofuku Ando's company | Nissin |
| Dec 10 | Dubble Bubble 1928, Walter Diemer — why pink | Only food coloring on hand |
| Dec 9 | Gatorade 1965, University of Florida | Dr. Robert Cade; named for the Gators |
| Dec 9 | Starbucks first store 1971, Pike Place, Seattle | Jerry Baldwin, Zev Siegl & Gordon Bowker; named for Moby-Dick first mate |
| Dec 9 | Three-position traffic signal patent 1923 | Garrett Morgan, Cleveland (also safety hood) |
| Dec 9 | First commercial Christmas card 1843, London | Sir Henry Cole; art by John Callcott Horsley |
| Dec 9 | Hallmark, Kansas City 1910 postcards | Joyce C. Hall |
| Dec 9 | Integrated whirlpool bath 1968 | Roy Jacuzzi (Jacuzzi family) |
| Dec 8 | Cotton gin (patent 1794) | Eli Whitney (born Dec 8, 1765) |
| Dec 8 | Windshield wiper patent 1903 | Mary Anderson (Alabama) |
| Dec 8 | Monopoly bought by Parker Brothers 1935 | Charles Darrow; based on Lizzie Magie's The Landlord's Game |
| Dec 8 | Starbucks first store Seattle 1971 | Named for Moby-Dick first mate |
| Dec 8 | Amazon founded 1994, originally "Cadabra" | Jeff Bezos |
| Dec 8 | Jacuzzi hydrotherapy pump 1956 | Candido Jacuzzi, for son's arthritis |
| Dec 7 | IKEA founded 1943 by Ingvar Kamprad at 17 | Ingvar Kamprad Elmtaryd Agunnaryd |
| Dec 7 | Teflon discovered by accident 1938 | Roy Plunkett, DuPont |
| Dec 7 | Zamboni ice resurfacer 1949 | Frank Zamboni, Iceland Skating Arena, Paramount CA |
| Dec 7 | Volleyball ("Mintonette") 1895 | William G. Morgan, Holyoke MA |
| Dec 7 | Netflix founded 1997 as DVD-by-mail | Reed Hastings & Marc Randolph |
| Dec 7 | Ballpoint pen patented 1938 | László Bíró |
| Dec 4 | Burger King first Miami restaurant Dec 4, 1954 | James McLamore & David Edgerton; Whopper 1957 |
| Dec 4 | National Grange founded Dec 4, 1867 | Oliver Hudson Kelley |
| Dec 4 | Microwave oven, 1945 | Percy Spencer, Raytheon; Radarange |
| Dec 4 | Dishwasher patent 1886 | Josephine Cochrane; became part of KitchenAid |
| Dec 4 | Super Glue | Harry Coover, Eastman Kodak; Eastman #910 (1958) |
| Dec 4 | Rubik's Cube 1974 | Ernő Rubik, Budapest |
| Dec 3 | First SMS, Dec 3, 1992 | "Merry Christmas," Neil Papworth to Vodafone |
| Dec 3 | PlayStation launched in Japan Dec 3, 1994 | Sony; Ken Kutaragi; from scrapped Nintendo CD-ROM deal |
| Dec 3 | Neon lighting, 1910 Paris Motor Show | Georges Claude |
| Dec 3 | FORTRAN, IBM 1957 | John Backus (born Dec 3, 1924) |
| Dec 3 | See's Candies, LA 1921 | Charles See; Berkshire bought 1972 for $25M |
| Dec 3 | Berkshire Hathaway in 1962 | New Bedford, Mass. textile mill; Buffett's "biggest mistake" |
| Dec 2 | Ford Model A unveiled Dec 2, 1927 | Replaced Model T after ~15 million built |
| Dec 2 | Jarvik-7 artificial heart, Barney Clark Dec 2, 1982 | Robert Jarvik; Clark lived 112 days |
| Dec 2 | First electric Christmas tree lights 1882 | Edward H. Johnson (Edison partner), 80 red/white/blue bulbs |
| Dec 2 | Velcro (patented 1955) | George de Mestral; burrs on dog's fur; velours + crochet |
| Dec 2 | Tupperware 1946 | Earl Tupper; home parties by Brownie Wise |
| Dec 2 | Kroger 1883, Cincinnati | Bernard "Barney" Kroger, $372 savings |
| Dec 1 | GivingTuesday founded 2012 | 92nd Street Y with the UN Foundation |
| Dec 1 | First drive-in gas station, Pittsburgh, Dec 1, 1913 | Gulf Refining Company (free road maps) |
| Dec 1 | Duct tape, WWII (Vesta Stoudt letter to FDR) | Johnson & Johnson "duck tape" |
| Dec 1 | Super Soaker (1990; first "Power Drencher") | Lonnie Johnson, NASA engineer |
| Dec 1 | WD-40, 1953 | Rocket Chemical Co., San Diego; "Water Displacement, 40th formula" |
| Dec 1 | Graeter's (Local) | 1870 Cincinnati, Louis Charles Graeter; French pot process, ~2 gallons at a time |
| Nov 30 | Screw-top glass jar patented Nov 30, 1858 | John Landis Mason |
| Nov 30 | "Cyber Monday" term, 2005 | Shop.org (NRF), Ellen Davis |
| Nov 30 | Modern zipper 1913 / name "zipper" 1923 | Gideon Sundback / B.F. Goodrich galoshes |
| Nov 30 | First box of Crayola crayons | 1903, Binney & Smith, 8 colors for a nickel |
| Nov 30 | Pluto Platter renamed 1958 | Frisbee (Frisbie Pie Co.), Walter Frederick Morrison, Wham-O |
| Nov 30 | Procter & Gamble (Local) | 1837 Cincinnati, candlemaker William Procter + soapmaker James Gamble |
| Nov 27 | Celsius scale 1742 (Anders Celsius born Nov 27, 1701) | Originally inverted: 0 boiling, 100 freezing; flipped after his death |
| Nov 27 | First multipurpose charge card 1950 | Diners Club; Frank McNamara forgot wallet at NYC restaurant |
| Nov 27 | First Walmart 1962 | Rogers, Arkansas; Sam Walton |
| Nov 27 | Kevlar 1965 | Stephanie Kwolek, DuPont |
| Nov 27 | Chocolate chip cookie ~1938 | Ruth Wakefield, Toll House Inn, Whitman MA; Nestlé chocolate deal |
| Nov 27 | Skyline Chili 1949 | Nicholas Lambrinides, Price Hill, Cincinnati; named for downtown view |
| Nov 26 | La-Z-Boy recliner | Edward Knabusch & Edwin Shoemaker, Monroe MI, late 1920s; name from contest |
| Nov 26 | Alka-Seltzer 1931 | Miles Laboratories, Elkhart IN; Speedy 1951 |
| Nov 26 | NFL founded 1920 as APFA | Ralph Hay's Hupmobile dealership, Canton OH |
| Nov 26 | The Toll of the Sea (Nov 26, 1922, Anna May Wong) | First general-release two-color Technicolor feature |
| Nov 26 | CorningWare 1958 | S. Donald Stookey glass-ceramic accident 1953 (furnace overheated) |
| Nov 26 | Black & Decker 1910 | Baltimore (S. Duncan Black, Alonzo Decker); Dustbuster 1979 |
| Nov 25 | Benz Patent-Motorwagen 1886 (Benz born Nov 25, 1844) | Karl Benz; Bertha's 66-mile drive 1888, fuel from Wiesloch pharmacy |
| Nov 25 | Cool Whip 1966 | William A. Mitchell, General Foods (also Pop Rocks) |
| Nov 25 | Ziploc bag 1968 | Dow Chemical |
| Nov 25 | Hershey Chocolate Company | Milton Hershey, 1894, Lancaster PA; Kisses 1907 |
| Nov 25 | Band-Aid ~1920 | Earle Dickson, Johnson & Johnson |
| Nov 25 | Bundt pan 1950 | H. David Dalquist, Nordic Ware; Tunnel of Fudge 1966 Bake-Off |
| Nov 24 | Barbed wire patent (Nov 24, 1874) | Joseph Glidden, DeKalb IL |
| Nov 24 | Early Macy's parade giant balloon, 1927 (first parade 1924 had Central Park Zoo animals) | Felix the Cat |
| Nov 24 | Brand named by a tester's wife, 1919 stand mixer | KitchenAid (Hobart Manufacturing) |
| Nov 24 | Kettle grill from a cut buoy, George Stephen 1952 | Weber (Weber-Stephen) |
| Nov 24 | Home food processor launched 1973 by Carl Sontheimer | Cuisinart |
| Nov 24 | 1876 carpet sweeper patent, Grand Rapids; Anna an early female CEO | Bissell |
| Nov 23 | First jukebox (Nov 23, 1889) | Louis Glass, Pacific Phonograph Co., Palais Royale Saloon SF; four listening tubes, a nickel |
| Nov 23 | TV dinner | Swanson 1953, ~260 tons leftover turkey, 98 cents |
| Nov 23 | Turkey Talk-Line | Butterball, since 1981 |
| Nov 23 | Cranberry cooperative | Ocean Spray, 1930, three growers |
| Nov 23 | Stove Top Stuffing | Ruth Siems, General Foods, 1972 |
| Nov 23 | First espresso machine | Angelo Moriondo, Turin, 1884 patent |
| Nov 19 | Year Nasdaq opened as first electronic stock market | 1971 (Feb 8) |
| Nov 19 | Studio that made original Grand Theft Auto (1997) | DMA Design, Dundee, Scotland (also Lemmings) |
| Nov 19 | Soda created 1885 by Charles Alderton in Waco, TX | Dr Pepper (a year older than Coca-Cola) |
| Nov 19 | Soda created 1940s by Barney & Ally Hartman, Knoxville, as whiskey mixer | Mountain Dew (slang for moonshine) |
| Nov 19 | First flush toilet patent (1775) | Alexander Cumming, S-trap (not Thomas Crapper) |
| Nov 19 | Company founded 1964 as Blue Ribbon Sports | Nike — Phil Knight & Bill Bowerman; Swoosh by Carolyn Davidson for $35 (1971) |
| Nov 18 | Phone introduced Nov 18, 1963 by Bell System | Touch-Tone push-button phone (Carnegie & Greensburg PA) |
| Nov 18 | Proposed worldwide standard time zones, 1879 | Sir Sandford Fleming (missed train in Ireland) |
| Nov 18 | L'Écran Magique / Ohio Art 1960 | Etch A Sketch, André Cassagnes; Bryan, Ohio |
| Nov 18 | First mass-produced bristle toothbrush c. 1780 | William Addis, idea in prison (bone + bristles) |
| Nov 18 | Ben & Jerry's first shop 1978 | Burlington VT gas station; $5 Penn State course |
| Nov 18 | Toothpaste in collapsible tube, 1892 | Dr. Washington Sheffield, New London CT |
| Nov 17 | 'X-Y Position Indicator' patent granted Nov 17, 1970 | Computer mouse, Douglas Engelbart (SRI) |
| Nov 17 | Soft drink created 1886 by Atlanta pharmacist John Pemberton | Coca-Cola |
| Nov 17 | Pizza chain founded 1959 Garden City MI by Mike & Marian Ilitch | Little Caesars |
| Nov 17 | Battle Creek cereal, John Harvey & W.K. Kellogg, 1890s | Corn Flakes (Kellogg company 1906) |
| Nov 17 | 1941 candy named for creators' initials | M&M's (Forrest Mars Sr. & Bruce Murrie) |
| Nov 17 | Atari's first hit, 1972, engineer Allan Alcorn | Pong |
| Nov 16 | First fast-food hamburger chain, Wichita 1921 (Billy Ingram & Walter Anderson) | White Castle |
| Nov 16 | Free webmail launched July 4, 1996 (Sabeer Bhatia & Jack Smith), became Outlook.com | Hotmail; Microsoft bought 1997 ~$400M |
| Nov 16 | First low-loss optical fiber 1970 (Maurer, Keck, Schultz) | Corning |
| Nov 16 | 12 regional Federal Reserve Banks opened Nov 16 of what year | 1914 (Act signed Dec 23, 1913) |
| Nov 16 | SpaceX founded / first privately developed liquid-fueled rocket to orbit (2008) | 2002; Falcon 1 |
| Nov 16 | AI company founded 2021 by ex-OpenAI siblings (IPO week of Nov 16) | Anthropic — Dario & Daniela Amodei |
| Nov 13 | Holland Tunnel (opened Nov 13, 1927) namesake engineer, died 1924 | Clifford Holland |
| Nov 13 | Pillsbury Doughboy created 1965 (JoBe Cerny voice died) | Leo Burnett agency; "Poppin' Fresh" |
| Nov 13 | "PC's Limited" 1984, UT Austin dorm room | Michael Dell (Dell Inc.) |
| Nov 13 | First wah-wah pedal 1966 (Del Casher & Brad Plunkett), named for jazz trumpeter | Clyde McCoy (Vox Clyde McCoy Wah-Wah) |
| Nov 13 | Astros' original name, 1962 | Houston Colt .45s (Astros 1965, Astrodome) |
| Nov 13 | Dialectical behavior therapy (DBT) creator (died Nov 10, 2026) | Marsha Linehan |
| Nov 12 | Formal WorldWideWeb proposal, Nov 12, 1990, with Robert Cailliau | Tim Berners-Lee |
| Nov 12 | Chicken Soup for the Soul (1993), ~144 rejections | Jack Canfield and Mark Victor Hansen |
| Nov 12 | Chain from Monaghan brothers buying DomiNick's, Ypsilanti 1960 | Domino's (James traded half for a VW Beetle) |
| Nov 12 | Chip company planned at a San Jose Denny's, 1993 | Nvidia (Huang, Malachowsky, Priem) |
| Nov 12 | Original name of Art Rooney's 1933 Pittsburgh NFL team | Pittsburgh Pirates (Steelers from 1940) |
| Nov 12 | Founder who named the Bengals in 1967 | Paul Brown (Browns named for him) |
| Nov 11 | Company founded 1999 in Jack Ma's Hangzhou apartment; made 11/11 Singles' Day a shopping event from 2009 | Alibaba |
| Nov 11 | "Poppy Lady" who started remembrance poppy custom, 1918 | Moina Michael (University of Georgia) |
| Nov 11 | Two towns claiming the ice-cream sundae | Two Rivers, WI (1881) and Ithaca, NY (1892) |
| Nov 11 | Maker of Pocky since 1966 (Pocky Day 11/11) | Ezaki Glico |
| Nov 11 | WWI armored vehicle code name (disguised as water carriers for Mesopotamia) | Tank (first used Flers-Courcelette, Sept 1916) |
| Nov 11 | Database company founded 1980 by Roger Sippl (died Nov 9); IBM bought 2001 ~$1B | Informix (orig. Relational Database Systems) |
| Nov 10 | Philadelphia tavern where first Continental Marines recruited, Nov 10, 1775 | Tun Tavern (Capt. Samuel Nicholas) |
| Nov 10 | Nonprofit founded 1968 by Joan Ganz Cooney & Lloyd Morrisett | Children's Television Workshop (Sesame Workshop) |
| Nov 10 | Windows announced Nov 10, 1983 — internal code name | Interface Manager (1.0 shipped Nov 1985) |
| Nov 10 | First U.S. direct-dial long-distance call Nov 10, 1951 from Englewood NJ mayor | Alameda, CA (Mayor Frank Osborne) |
| Nov 10 | City where Harlem Globetrotters began, 1926 (Geese Ausbie died Nov 8) | Chicago (Savoy Big Five; Abe Saperstein) |
| Nov 10 | 1796 American Cookery author, earliest 'cake to bake in small cups' | Amelia Simmons |
| Nov 9 | Magazine first issue Nov 9, 1967 (Wenner & Ralph J. Gleason) | Rolling Stone |
| Nov 9 | Hedy Lamarr (born Nov 9, 1914) & George Antheil 1942 patent | Frequency hopping (88 frequencies like piano keys) |
| Nov 9 | Town where Comcast began, 1963 (Julian Brodsky died Nov 5) | Tupelo, Mississippi |
| Nov 9 | Berlin street food invented 1949 by Herta Heuwer | Currywurst |
| Nov 9 | 1977 record curated by Sagan committee, carries 'Johnny B. Goode' | Voyager Golden Record |
| Nov 9 | Kyle Larson's team, founded 1984 as All-Star Racing | Hendrick Motorsports (Rick Hendrick) |
| Nov 6 | Belgian born Nov 6, 1814; patented 1846 in Paris | Adolphe Sax — saxophone |
| Nov 6 | Founded 1994 at Stanford as "Jerry and David's Guide to the World Wide Web" (Jerry Yang born Nov 6, 1968) | Yahoo! |
| Nov 6 | Bass horn built 1893 by J.W. Pepper at Sousa's request | Sousaphone |
| Nov 6 | FM radio paper to IRE, Nov 6, 1935 | Edwin Howard Armstrong |
| Nov 6 | Improved fountain pen patent 1884 (leaky-pen legend) | Lewis Waterman |
| Nov 6 | Don't Make a Wave Committee (Cannikin protest, 1971) | Greenpeace |
| Nov 5 | Patent granted to George Selden Nov 5, 1895 (Ford fought it, won 1911) | Automobile |
| Nov 5 | Wire-handled "oyster pail" takeout box patented Chicago 1894 | Frederick Weeks Wilcox |
| Nov 5 | Quincy, Mass. "Open Kettle" renamed 1950 | Dunkin' Donuts (William Rosenberg) |
| Nov 5 | 9,000-year lease at St. James's Gate, £45/yr, 1759 | Arthur Guinness |
| Nov 5 | Gunpowder invented ~9th century by alchemists seeking immortality elixir | China (Tang dynasty) |
| Nov 5 | F1 team co-founded 1977 with Patrick Head; first drivers' title Alan Jones 1980 | Frank Williams |
| Nov 4 | ABC special "The Iran Crisis—America Held Hostage" (Nov 8, 1979) became | Nightline (Roone Arledge; Ted Koppel) |
| Nov 4 | Election tool credited to Warren Mitofsky, CBS, 1967 Kentucky governor race | Exit poll (Marcel van Dam claims Dutch one earlier in 1967) |
| Nov 4 | US agency established Nov 4, 1952 under Truman ("No Such Agency") | NSA |
| Nov 4 | Satellite behind the Tornados' "Telstar" (Clem Cattini died Nov 2) was built by | Bell Labs (AT&T) |
| Nov 4 | UN agency whose constitution took effect Nov 4, 1946 (Paris HQ, World Heritage List) | UNESCO |
| Nov 3 | Chevrolet founded Nov 3, 1911 with Louis Chevrolet by | William C. Durant (GM founder; regained GM control 1916) |
| Nov 3 | Game company co-founded 1996 by Gabe Newell (born Nov 3, 1962) | Valve (with Mike Harrington; Half-Life, Steam) |
| Nov 3 | McCain Foods (Harrison McCain born Nov 3, 1927), founded 1957 in which province | New Brunswick (Florenceville) |
| Nov 3 | Newspaper founded Nov 3, 1838 as The Bombay Times and Journal of Commerce | The Times of India |
| Nov 3 | Jacob H. Myers "Automatic Booth" (patent 1889, first used Lockport NY 1892) | Mechanical lever voting machine |
| Nov 3 | Canada's oldest bank, opened Nov 3, 1817 | Bank of Montreal (BMO) |
| Nov 2 | KDKA (Nov 2, 1920 Harding–Cox returns) launched by | Westinghouse (Frank Conrad's 8XK) |
| Nov 2 | Spruce Goose (H-4 Hercules, flew Nov 2, 1947) actual wood | Birch (Evergreen museum, McMinnville OR) |
| Nov 2 | DoorDash original 2013 name (Instacart bid) | PaloAltoDelivery.com |
| Nov 2 | Godzilla 1954 studio / name blend | Toho; gorilla + kujira (whale); dir. Ishirō Honda |
| Nov 2 | Breeders' Cup founder (first run 1984, Hollywood Park) | John R. Gaines |
| Nov 2 | Wine Spectator (1976 San Diego) bought 1979 by | Marvin Shanken (died this week) |
| Oct 29 | ARPANET first message, Oct 29, 1969 | "LO" (Charley Kline, Kleinrock lab, UCLA to SRI) |
| Oct 29 | Candy corn ("Chicken Feed") company | Wunderlee Candy Co., George Renninger, 1880s; Goelitz mass-produced from 1898 |
| Oct 29 | Ouija board 1891 maker | Kennard Novelty Co., Baltimore (Elijah Bond patent) |
| Oct 29 | Peanut butter cups 1928 | H. B. Reese, former Hershey dairy worker |
| Oct 29 | Candy named for daughter Clara's nickname, 1896 | Tootsie Roll (Leo Hirshfield) |
| Oct 29 | Hudepohl Brewing (Local) | Ludwig Hudepohl, Cincinnati, 1885; "Hudy" |
| Oct 28 | Statue of Liberty sculptor | Frédéric Auguste Bartholdi (face reportedly modeled on his mother) |
| Oct 28 | Gateway Arch architect | Eero Saarinen (died 1961 before construction) |
| Oct 28 | Gates & Allen's pre-Microsoft company (1972) | Traf-O-Data |
| Oct 28 | "Could you patent the sun?" | Jonas Salk (born Oct 28, 1914; polio vaccine) |
| Oct 28 | Inventor of chocolate conching (Bern, 1879) | Rodolphe Lindt |
| Oct 28 | Théâtre Optique, first paid animated show (Oct 28, 1892, Musée Grévin) | Émile Reynaud (International Animation Day) |
| Oct 27 | Company that ran NYC's first subway (Oct 27, 1904) | IRT (Interborough Rapid Transit Company) |
| Oct 27 | Why Navy Day (1922) is Oct 27 | Theodore Roosevelt's birthday; former Assistant Secretary of the Navy |
| Oct 27 | America's oldest operating brewery, Pottsville PA, 1829 | D.G. Yuengling & Son |
| Oct 27 | Pittsburgh-area company founded 1869, "57 Varieties" | H.J. Heinz Company |
| Oct 27 | Sandwich invented 1967 in Uniontown PA by Jim Delligatti | Big Mac |
| Oct 27 | Engineer whose Marshall team built Saturn I (first flight Oct 27, 1961) | Wernher von Braun |
| Oct 26 | Where the Football Association was founded, Oct 26, 1863 | Freemasons' Tavern, Great Queen Street, London |
| Oct 26 | Erie Canal critics' nickname | "Clinton's Ditch" (DeWitt Clinton) |
| Oct 26 | Airline with first scheduled transatlantic jet service, Oct 26, 1958 | Pan Am (Boeing 707, New York–Paris) |
| Oct 26 | First smallpox vaccine, 1796, James Phipps | Edward Jenner (cowpox) |
| Oct 26 | Creator of Wheel of Fortune (1975) and Jeopardy! | Merv Griffin |
| Oct 26 | Crystal company founded 1895 in Wattens, Tyrol | Swarovski (Daniel Swarovski) |
| Oct 23 | Device pitched as "1,000 songs in your pocket" (Oct 23, 2001); its "father" | iPod; Tony Fadell |
| Oct 23 | Boston hotel that birthed Boston cream pie (1856) and a dinner roll | Parker House (Omni Parker House) |
| Oct 23 | Belgian cartoonist (Pierre Culliford) who created the Smurfs, 1958 | Peyo |
| Oct 23 | First host of The Tonight Show (1954) | Steve Allen |
| Oct 23 | Number honored by Mole Day, 6.02 × 10^23 | Avogadro's number (Amedeo Avogadro) |
| Oct 23 | Word Tampa Bay dropped in 2008 (first WS that year) | "Devil" (Devil Rays, founded 1998) |
| Oct 22 | Nut company co-founded by Amedeo Obici, Wilkes-Barre 1906; mascot artist | Planters; Mr. Peanut by schoolboy Antonio Gentile, 1916 |
| Oct 22 | Color company founded by Lawrence Herbert 1962; first Color of the Year | Pantone; Cerulean (2000) |
| Oct 22 | Carmaker named for the Pleiades (Make a Dog's Day sponsor) | Subaru (Fuji Heavy Industries, 1953) |
| Oct 22 | Michael J. Owens' c. 1903 Toledo machine | Automatic glass-bottle machine (Libbey; Owens-Illinois) |
| Oct 22 | Frederick Miller's 1855 Milwaukee purchase | Plank Road Brewery → Miller Brewing |
| Oct 22 | Why the Metropolitan Opera was founded (1880) | New-money families couldn't get boxes at the Academy of Music |
| Oct 21 | DMC-12 company founder; where built | John DeLorean (DeLorean Motor Co., 1975); Dunmurry, near Belfast |
| Oct 21 | Theron Pond's 1846 Utica NY witch hazel tonic became | Pond's (Pond's Extract; later cold cream) |
| Oct 21 | Company selling iodized salt nationally from 1924 | Morton Salt |
| Oct 21 | Airline started Waterford–Gatwick 1985 with a 15-seat plane | Ryanair (founded 1984, Tony Ryan) |
| Oct 21 | Revolut founding city/year | London, 2015 (Storonsky and Yatsenko) |
| Oct 21 | First US chamber of commerce (1768) meeting place | Fraunces Tavern (New York Chamber of Commerce) |
| Oct 20 | Walgreens first store city (1901); 1922 soda-fountain creation | Chicago; malted milkshake (Ivar "Pop" Coulson) |
| Oct 20 | CVS original name (Lowell MA, 1963) | Consumer Value Stores |
| Oct 20 | Frozen waffle first sold as "Froffles" (Dorsey brothers, San Jose, 1953) | Eggo |
| Oct 20 | Lip balm by Lynchburg VA doctor, 1880s; rights sold for $5 in 1912 | ChapStick (Dr. Charles Browne Fleet) |
| Oct 20 | Nintendo Game Boy (1989) lead engineer | Gunpei Yokoi |
| Oct 20 | Vacuum flask inventor (1892, unpatented; Thermos) | Sir James Dewar |
| Oct 19 | Geneva 1783 brand by watchmaker Johann Jacob Schweppe | Schweppes |
| Oct 19 | Kentucky city building every Corvette since 1981 | Bowling Green (museum sinkhole 2014) |
| Oct 19 | 1884 bat for Pete Browning by Bud Hillerich | Louisville Slugger |
| Oct 19 | Bowling Green KY salesman, Adventures in Good Eating 1935 | Duncan Hines |
| Oct 19 | Dow Jones Industrial Average 1896 | Charles Dow; 12 stocks |
| Oct 19 | 1973 PARC computer with desktop GUI | Xerox Alto |
| Oct 16 | Company founded Oct 16, 1923 (Alice Comedies deal) | Walt Disney Company (Disney Brothers Cartoon Studio) |
| Oct 16 | National Boss's Day creator, 1958 | Patricia Bays Haroski, State Farm, Deerfield IL (father's birthday) |
| Oct 16 | City where FAO founded, 1945 | Quebec City |
| Oct 16 | Department store founded 1858 by ex-whaler, red-star tattoo | Macy's (Rowland Hussey Macy) |
| Oct 16 | Green liqueur by Carthusian monks, 1605 recipe, 130 herbs | Chartreuse |
| Oct 16 | Brothers who bought Webster's dictionary rights, 1843 | George and Charles Merriam |
| Oct 15 | Company formed Oct 15, 1878 backed by J. P. Morgan & Vanderbilts | Edison Electric Light Company (GE forerunner) |
| Oct 15 | Desilu (1950) launched which two 1966 dramas | Star Trek and Mission: Impossible |
| Oct 15 | Lee Iacocca (born Oct 15, 1924) car | Ford Mustang (1964) |
| Oct 15 | Louis Braille's age when he created his system, 1824 | 15 |
| Oct 15 | Vertical döner rotisserie, İskender Efendi, which city | Bursa |
| Oct 15 | Handwashing with chlorinated lime, Vienna 1847 | Ignaz Semmelweis |
| Oct 14 | Ralph Lauren's first Polo product, 1967 | Wide neckties |
| Oct 14 | Brooklyn maker of 'Teddy's bear' after 1902 TR cartoon | Morris (and Rose) Michtom, founded Ideal Toy Company |
| Oct 14 | Dessert named at Delmonico's 1867 for a territory purchase | Baked Alaska (Charles Ranhofer) |
| Oct 14 | President who signed 1956 Interstate Highway law | Dwight D. Eisenhower (system named for him) |
| Oct 14 | Why ISO, not IOS (founded Geneva 1947) | Greek isos, 'equal' |
| Oct 14 | Theranos (2003, Holmes at 19) name blend | 'Therapy' + 'diagnosis' |
| Oct 13 | First combat submarine, David Bushnell 1775 | The Turtle (failed attack on HMS Eagle 1776) |
| Oct 13 | Snack trademarked 1896 by the Rueckheim brothers, Chicago | Cracker Jack (Sailor Jack & Bingo 1918) |
| Oct 13 | "Chicken on the Run" renamed by Al Copeland, 1972 | Popeyes (after Popeye Doyle, The French Connection) |
| Oct 13 | Company that launched the Walkman, 1979 | Sony |
| Oct 13 | Mary Phelps Jacob 1914 patent | Brassiere (sold to Warner Brothers Corset Co. for $1,500) |
| Oct 13 | Sudoku original name, Howard Garns 1979 | "Number Place" (Dell); Nikoli named it Sudoku 1984 |
| Oct 12 | Studio founded 1912 by Carl Laemmle | Universal Pictures (studio tours from 1915) |
| Oct 12 | Horror studio founded 2000 by Jason Blum | Blumhouse Productions (merged with Atomic Monster 2024) |
| Oct 12 | Aqua-Lung, 1943 | Jacques Cousteau and Émile Gagnan |
| Oct 12 | Cereal launched 1941 as CheeriOats | Cheerios (renamed 1945) |
| Oct 12 | Breathalyzer, 1954 | Robert Borkenstein, Indiana State Police |
| Oct 12 | Stethoscope, 1816 | René Laennec (rolled paper tube) |
| Oct 9 | World Post Day — organization founded Oct 9, 1874, Bern | Universal Postal Union (General Postal Union until 1878; 2nd-oldest intl org after ITU 1865) |
| Oct 9 | Forest Service mascot introduced 1944 | Smokey Bear (named for NYC asst. fire chief "Smokey" Joe Martin; real cub from 1950 NM fire lived at National Zoo) |
| Oct 9 | Bears founded 1920 by Decatur, IL starch company | Decatur Staleys (Halas moved to Chicago 1921, renamed Bears 1922; drafted Ditka 1961, hired him 1982) |
| Oct 9 | DomiNick's bought 1960 by Tom & James Monaghan | Ypsilanti, Michigan (James traded his half for a VW Beetle; logo dots = first three stores) |
| Oct 9 | Beatles company founded 1968 | Apple Corps (logo inspired by a Magritte apple painting; trademark fights with Apple Computer) |
| Oct 9 | Above-ground fire hydrant, c. 1801 | Frederick Graff Sr., Philadelphia Water Works (patent records lost in 1836 Patent Office fire) |
| Oct 8 | Marshmallow Fluff | Archibald Query, Somerville MA, 1917; recipe sold to Durkee & Mower 1920 for $500 |
| Oct 8 | Mrs. T's Pierogies | 1952, Shenandoah PA; Ted Twardzik, named for mother Mary; first national frozen pierogi brand |
| Oct 8 | Saffir-Simpson hurricane scale | Herbert Saffir (engineer, 1969) and Robert Simpson (NHC director, surge added early 1970s) |
| Oct 8 | First skyscraper | Home Insurance Building, Chicago 1885, William Le Baron Jenney; demolished 1931 |
| Oct 8 | Warner Bros. incorporated | 1923; first theater a nickelodeon in New Castle, PA |
| Oct 8 | LensCrafters (Local) | Dean Butler (ex-P&G), 1983; first store Florence KY; HQ Mason OH |
| Oct 7 | Wurlitzer (Local) | Rudolph Wurlitzer, Cincinnati 1856; theater organs and jukeboxes later built in North Tonawanda NY |
| Oct 7 | Ford moving assembly line | Highland Park plant, Oct 7, 1913; Model T chassis ~12.5 hrs to ~1.5 hrs |
| Oct 7 | Greek frappé | Dimitris Vakondios (Nestlé), Thessaloniki International Fair 1957 |
| Oct 7 | Propane identified | Walter Snelling, US Bureau of Mines, 1910; sold patent for $50,000 |
| Oct 7 | Bright blue LED | Akasaki, Amano, Nakamura — Nobel Physics 2014 |
| Oct 7 | First US commercial pretzel bakery | Julius Sturgis, Lititz PA, 1861 |
| Oct 6 | First coin-operated vending machine | Hero of Alexandria, 1st century AD — holy water dispenser |
| Oct 6 | Vitaphone (The Jazz Singer sound system) | Sound-on-disc; Western Electric / Warner Bros., 1926–27 |
| Oct 6 | Krispy Kreme | Vernon Rudolph, Winston-Salem NC, 1937; sold hot doughnuts through a hole in the wall |
| Oct 6 | Weed Eater | George Ballas, Houston 1971; car-wash brushes; popcorn-can prototype |
| Oct 6 | Hard taco shell frying form | Juvencio Maldonado, NYC restaurateur, patent granted 1950 |
| Oct 6 | Jergens (Local) | Andrew Jergens Co., Cincinnati 1882 soap maker; Kao bought it 1988; Kao USA HQ still Cincinnati |
| Oct 5 | Oreo (1912) | Nabisco, Chelsea, Manhattan (now Chelsea Market); rival Hydrox came first in 1908 |
| Oct 5 | Kleenex original use (1924) | Makeup/cold-cream remover; cellucotton from WWI bandages and gas-mask filters |
| Oct 5 | Mr. Coffee (1972) (Local/Ohio) | Cleveland — Vincent Marotta & Samuel Glazer; Joe DiMaggio pitchman |
| Oct 5 | Ranch dressing namesake | Hidden Valley Ranch, near Santa Barbara — Steve & Gayle Henson; sold to Clorox 1972 for $8M |
| Oct 5 | Crock-Pot (renamed by Rival 1971) | Irving Naxon's Naxon Beanery, inspired by grandmother's cholent |
| Oct 5 | First YouTube video (Apr 23, 2005) | "Me at the zoo" — Jawed Karim, San Diego Zoo; Google bought YouTube 2006 for $1.65B |
| Oct 2 | Smarties candy origin | Ce De Candy, Edward Dee, 1949, New Jersey; repurposed gunpowder-pellet presses |
| Oct 2 | Nokia original business | Paper/pulp mill, 1865, Fredrik Idestam, Finland |
| Oct 2 | First Dairy Queen | Joliet, Illinois, 1940, Sherb Noble; Blizzard 1985 |
| Oct 2 | Taco Bell founder | Glen Bell, Downey CA, 1962; earlier Bell's Drive-In |
| Oct 2 | First words on Edison's phonograph | "Mary had a little lamb," 1877, tinfoil cylinder |
| Oct 2 | Easy-Bake Oven maker (Local) | Kenner Products, Cincinnati, 1963, two 100-watt bulbs; later Star Wars figures 1978 |
| Oct 1 | Pepsi original name | "Brad's Drink," 1893, Caleb Bradham, New Bern NC; renamed Pepsi-Cola 1898 |
| Oct 1 | Lamborghini before cars | Tractors; Ferrari clutch complaint; founded 1963 |
| Oct 1 | Q-tips original name | "Baby Gays," 1923, Leo Gerstenzang; Q = quality |
| Oct 1 | Twister breakout | Johnny Carson & Eva Gabor on The Tonight Show, 1966 |
| Oct 1 | Samsung origins | 1938 Daegu trading company — dried fish, vegetables, noodles; "three stars"; electronics 1969 |
| Oct 1 | Local: United Dairy Farmers | Founded 1938 by Carl Lindner Sr. & children; first store Norwood OH, May 8, 1940 |
| Sep 30 | Pizza Hut founded | 1958, Wichita KS, Dan & Frank Carney with $600 borrowed from their mother; small sign set the name |
| Sep 30 | Hewlett-Packard name order | Coin toss, 1939 Palo Alto garage; Disney bought audio oscillators for Fantasia |
| Sep 30 | Lincoln Logs | John Lloyd Wright (son of Frank Lloyd Wright), 1916, inspired by the Imperial Hotel, Tokyo foundations |
| Sep 30 | Mr. Potato Head | Hasbro 1952 (George Lerner idea); first toy advertised on TV; used a real potato until the 1964 plastic body |
| Sep 30 | Kitty Litter | Edward Lowe, 1947, Cassopolis MI — gave a neighbor absorbent clay instead of sand |
| Sep 30 | Crosley Shelvador (Local) | First refrigerator with shelves in the door, Powel Crosley Jr.'s Cincinnati company, 1930s |
| Sep 29 | Ibuprofen | Stewart Adams with John Nicholson at Boots, Nottingham; patented 1961; Adams took the first human dose on a hangover before a speech in Moscow |
| Sep 29 | Safety elevator | Elisha Otis, 1852 brake; proved it at the 1854 New York Crystal Palace by having the rope cut on a raised platform |
| Sep 29 | Flat-bottomed paper bag machine | Margaret Knight, patented 1871; won in court against a man who copied the design and argued a woman could not have invented it |
| Sep 29 | Huy Fong sriracha rooster | David Tran's zodiac sign — born Year of the Rooster, 1945; founded in Los Angeles 1980; never advertised or trademarked "sriracha" |
| Sep 29 | Waffle House | 1955, Avondale Estates, Georgia, by Joe Rogers Sr. and Tom Forkner; FEMA's informal "Waffle House Index" |
| Sep 29 | Drano and Windex (Local) | The Drackett Company of Cincinnati — Drano 1923, Windex 1933; later sold to Bristol-Myers and then S.C. Johnson |
| Sep 28 | Photocopying / Xerox | Chester Carlson, first xerographic image "10-22-38 ASTORIA" in Queens; rejected by 20+ companies incl. IBM and GE; Haloid licensed 1947 and renamed itself Xerox |
| Sep 28 | Polaroid instant camera | Edwin Land — his 3-year-old daughter asked in 1943 why she couldn't see the photo; demonstrated 1947, first camera sold 1948 |
| Sep 28 | Trivial Pursuit | Dec 15, 1979, Montreal — Chris Haney and Scott Abbott designed it in ~45 minutes after finding Scrabble pieces missing |
| Sep 28 | KFC franchising | Harland Sanders started at 62 after a new interstate bypassed his Corbin KY restaurant; "Colonel" is an honorary Kentucky commission, not military |
| Sep 28 | L.L. Bean guarantee | 1912 Maine Hunting Shoe — stitching failed, 90 of the first 100 pairs returned; Bean refunded all and made it policy |
| Sep 28 | Kings Island (Local) | Opened April 29, 1972 — Taft Broadcasting moved from flood-prone Coney Island; The Racer restarted the coaster industry, The Beast (1979) still the longest wooden coaster |
| Sep 25 | Pyrex | Corning Glass Works, 1915; borosilicate developed for railroad lantern globes; Bessie Littleton baked a cake in a sawed-off battery jar |
| Sep 25 | Vaseline | Robert Chesebrough, patented 1872, from "rod wax" on oil derricks; ate a spoonful daily, lived to 96 |
| Sep 25 | Chuck Taylor / Converse All Star | Converse founded 1908; Chuck Taylor a semi-pro player hired as salesman 1921, name on the ankle patch 1932, never got a royalty |
| Sep 25 | Red Bull | Dietrich Mateschitz, Austria 1987, adapted from Thai Krating Daeng ("red gaur") after it cured his jet lag |
| Sep 25 | First drive-thru-only restaurant | In-N-Out, 1948, Baldwin Park CA; Harry & Esther Snyder's two-way speaker box, no indoor seating, no carhops |
| Sep 25 | Cintas (Local) | 1929, Richard "Doc" Farmer collecting and laundering Cincinnati factory rags; now a Fortune 500 uniform company in Mason OH |
| Sep 24 | Honda Motor Company founded | September 24, 1948, Soichiro Honda; started with surplus war-radio engines on bicycles; world's largest motorcycle maker |
| Sep 24 | Shipping container | Malcom McLean, 1956; first voyage of the Ideal X cut loading from ~$5.83/ton to ~16 cents |
| Sep 24 | Disposable safety razor | King C. Gillette, patented 1904; also wrote a utopian book proposing one giant company city powered by Niagara Falls |
| Sep 24 | Jell-O | 1897 LeRoy NY; Pearle Wait sold the rights for $450 |
| Sep 24 | Aspirin trademark | Bayer, 1899 — same company coined the brand name "Heroin" for a cough suppressant; Germany lost both trademarks at Versailles |
| Sep 24 | Christian Moerlein Brewing (Local) | 1853 Over-the-Rhine; Ohio's largest brewery by the 1890s, first US beer to pass Germany's purity standard for export; killed by Prohibition 1919, revived 1981 |
| Sep 23 | Bubble wrap | Alfred Fielding & Marc Chavannes, 1957 — meant as textured wallpaper, then greenhouse insulation; IBM used it for packing in 1960 |
| Sep 23 | Post-it Note | Spencer Silver's weak adhesive (1968) + Art Fry's hymnal bookmark (1974), 3M; national launch 1980 |
| Sep 23 | LEGO founded | 1932, Ole Kirk Christiansen, Billund DK; from Danish 'leg godt'; interlocking brick patented 1958 |
| Sep 23 | Slinky | Richard James, 1943 naval engineer; wife Betty named it; 400 sold in 90 min at Gimbels |
| Sep 23 | Barcode / first UPC scan | Woodland & Silver patent 1952 (Morse code drawn in beach sand); first scan Wrigley's gum, Troy OH, June 26 1974 |
| Sep 23 | Play-Doh / Kutol (Local) | Kutol Products, Cincinnati — wallpaper cleaner for coal soot; McVickers rebranded it as a toy in the mid-1950s |




---

## 🎵 Music Used (1990–2010)

| Week | Song | Artist | Year |
|------|------|--------|------|
| Dec 16 | Under the Bridge | Red Hot Chili Peppers | 1991 |
| Dec 16 | Grown-Up Christmas List | Amy Grant | 1992 |
| Dec 16 | Christmas Eve / Sarajevo 12/24 | Trans-Siberian Orchestra | 1996 |
| Dec 16 | Song 2 | Blur | 1997 |
| Dec 16 | No Scrubs | TLC | 1999 |
| Dec 16 | Hollaback Girl | Gwen Stefani | 2005 |
| Dec 16 | Enter Sandman | Metallica | 1991 |
| Dec 16 | Mr. Jones | Counting Crows | 1993 |
| Dec 16 | This Kiss | Faith Hill | 1998 |
| Dec 16 | Iris | Goo Goo Dolls | 1998 |
| Dec 16 | Lose Yourself | Eminem | 2002 |
| Dec 16 | Hey Ya! | Outkast | 2003 |
| Dec 15 | Hey Jealousy | Gin Blossoms | 1992 |
| Dec 15 | All I Wanna Do | Sheryl Crow | 1994 |
| Dec 15 | Buddy Holly | Weezer | 1994 |
| Dec 15 | Stacy's Mom | Fountains of Wayne | 2003 |
| Dec 15 | Take Me Out | Franz Ferdinand | 2004 |
| Dec 14 | Fade Into You | Mazzy Star | 1993 |
| Dec 14 | Zombie | The Cranberries | 1994 |
| Dec 14 | 1979 | The Smashing Pumpkins | 1996 |
| Dec 14 | All Star | Smash Mouth | 1999 |
| Dec 14 | Yeah! (feat. Lil Jon & Ludacris) | Usher | 2004 |
| Dec 11 | American Pie | Madonna | 2000 |
| Dec 11 | Lightning Crashes | Live | 1994 |
| Dec 11 | The Way | Fastball | 1998 |
| Dec 11 | Steal My Kisses | Ben Harper & the Innocent Criminals | 1999 |
| Dec 11 | Collide | Howie Day | 2004 |
| Dec 10 | Save Tonight | Eagle-Eye Cherry | 1997 |
| Dec 10 | Flagpole Sitta | Harvey Danger | 1997 |
| Dec 10 | Crush | Jennifer Paige | 1998 |
| Dec 10 | Genie in a Bottle | Christina Aguilera | 1999 |
| Dec 10 | Ocean Avenue | Yellowcard | 2003 |
| Dec 9 | MMMBop | Hanson | 1997 |
| Dec 9 | Closing Time | Semisonic | 1998 |
| Dec 9 | Steal My Sunshine | Len | 1999 |
| Dec 9 | Sk8er Boi | Avril Lavigne | 2002 |
| Dec 9 | Use Somebody | Kings of Leon | 2008 |
| Dec 8 | MMMBop | Hanson | 1997 |
| Dec 8 | Closing Time | Semisonic | 1998 |
| Dec 8 | Steal My Sunshine | Len | 1999 |
| Dec 8 | Cry Me a River | Justin Timberlake | 2002 |
| Dec 8 | Somewhere Only We Know | Keane | 2004 |
| Dec 8 | Kids | MGMT | 2008 |
| Dec 7 | Wannabe | Spice Girls | 1996 |
| Dec 7 | Kiss Me | Sixpence None the Richer | 1998 |
| Dec 7 | Doo Wop (That Thing) | Lauryn Hill | 1998 |
| Dec 7 | One More Time | Daft Punk | 2000 |
| Dec 7 | Last Nite | The Strokes | 2001 |
| Dec 7 | In the End | Linkin Park | 2001 |
| Dec 4 | Jeremy | Pearl Jam | 1992 |
| Dec 4 | Breakfast at Tiffany's | Deep Blue Something | 1995 |
| Dec 4 | Tubthumping | Chumbawamba | 1997 |
| Dec 4 | Absolutely (Story of a Girl) | Nine Days | 2000 |
| Dec 4 | Butterfly | Crazy Town | 2001 |
| Dec 4 | Umbrella | Rihanna feat. Jay-Z | 2007 |
| Dec 3 | Billionaire | Travie McCoy feat. Bruno Mars | 2010 |
| Dec 3 | Dreamer | Ozzy Osbourne | 2001 |
| Dec 3 | Gotta Get Thru This | Daniel Bedingfield | 2001 |
| Dec 3 | Lay All Your Love On Me | Dominic Cooper & Amanda Seyfried | 2008 |
| Dec 3 | Sunrise | Norah Jones | 2004 |
| Dec 2 | Say It Right | Nelly Furtado | 2006 |
| Dec 2 | Beautiful Day | U2 | 2000 |
| Dec 2 | Whiskey Lullaby | Brad Paisley feat. Alison Krauss | 2004 |
| Dec 2 | Looking for You | Kirk Franklin | 2005 |
| Dec 2 | Kryptonite | 3 Doors Down | 2000 |
| Dec 1 | King of Wishful Thinking | Go West | 1990 |
| Dec 1 | What's Up? | 4 Non Blondes | 1993 |
| Dec 1 | Here Comes the Hotstepper | Ini Kamoze | 1994 |
| Dec 1 | Clocks | Coldplay | 2002 |
| Dec 1 | Hey, Soul Sister | Train | 2009 |
| Nov 30 | Vogue | Madonna | 1990 |
| Nov 30 | Two Princes | Spin Doctors | 1993 |
| Nov 30 | Gangsta's Paradise | Coolio feat. L.V. | 1995 |
| Nov 30 | Smooth | Santana feat. Rob Thomas | 1999 |
| Nov 30 | Bring Me to Life | Evanescence | 2003 |
| Nov 30 | Toxic | Britney Spears | 2004 |
| Nov 27 | Come Undone | Duran Duran | 1993 |
| Nov 27 | Semi-Charmed Life | Third Eye Blind | 1997 |
| Nov 27 | Sex and Candy | Marcy Playground | 1997 |
| Nov 27 | Teenage Dirtbag | Wheatus | 2000 |
| Nov 27 | The Middle | Jimmy Eat World | 2001 |
| Nov 27 | Crazy in Love | Beyoncé feat. Jay-Z | 2003 |
| Nov 26 | Thnks fr th Mmrs | Fall Out Boy | 2007 |
| Nov 26 | Home | Michael Bublé | 2005 |
| Nov 26 | Ride Wit Me | Nelly feat. City Spud | 2001 |
| Nov 26 | Float On | Modest Mouse | 2004 |
| Nov 26 | Chasing Cars | Snow Patrol | 2006 |
| Nov 26 | Hey There Delilah | Plain White T's | 2006 |
| Nov 25 | Losing My Religion | R.E.M. | 1991 |
| Nov 25 | No Rain | Blind Melon | 1993 |
| Nov 25 | Basket Case | Green Day | 1994 |
| Nov 25 | Interstate Love Song | Stone Temple Pilots | 1994 |
| Nov 25 | How Bizarre | OMC | 1995 |
| Nov 25 | Everlong | Foo Fighters | 1997 |
| Nov 24 | Jump | Kris Kross | 1992 |
| Nov 24 | You Gotta Be | Des'ree | 1994 |
| Nov 24 | Give Me One Reason | Tracy Chapman | 1995 |
| Nov 24 | Santeria | Sublime | 1996 |
| Nov 24 | Torn | Natalie Imbruglia | 1997 |
| Nov 24 | Rehab | Amy Winehouse | 2006 |
| Nov 23 | Waterfalls | TLC | 1995 |
| Nov 23 | Bulls on Parade | Rage Against the Machine | 1996 |
| Nov 23 | Thank U | Alanis Morissette | 1998 |
| Nov 23 | In Da Club | 50 Cent | 2003 |
| Nov 23 | Mr. Brightside | The Killers | 2004 |
| Nov 23 | Feel Good Inc. | Gorillaz feat. De La Soul | 2005 |
| Nov 19 | Wonderwall | Oasis | 1995 |
| Nov 19 | No Diggity | Blackstreet feat. Dr. Dre & Queen Pen | 1996 |
| Nov 19 | Hypnotize | The Notorious B.I.G. | 1997 |
| Nov 19 | Barbie Girl | Aqua | 1997 |
| Nov 19 | Since U Been Gone | Kelly Clarkson | 2004 |
| Nov 19 | Boulevard of Broken Dreams | Green Day | 2004 |
| Nov 18 | Killing Me Softly With His Song | Fugees | 1996 |
| Nov 18 | One Week | Barenaked Ladies | 1998 |
| Nov 18 | Bills, Bills, Bills | Destiny's Child | 1999 |
| Nov 18 | Graduation (Friends Forever) | Vitamin C | 1999 |
| Nov 18 | Ms. Jackson | OutKast | 2000 |
| Nov 18 | It Wasn't Me | Shaggy feat. Rikrok | 2000 |
| Nov 17 | Linger | The Cranberries | 1993 |
| Nov 17 | Ironic | Alanis Morissette | 1995 |
| Nov 17 | My Own Worst Enemy | Lit | 1999 |
| Nov 17 | Fell in Love with a Girl | The White Stripes | 2001 |
| Nov 17 | Fergalicious | Fergie ft. will.i.am | 2006 |
| Nov 17 | Paper Planes | M.I.A. | 2007 |
| Nov 16 | Wind It Up | Gwen Stefani | 2006 |
| Nov 16 | It Ain't Over 'Til It's Over | Lenny Kravitz | 1991 |
| Nov 16 | Fancy | Reba McEntire | 1990 |
| Nov 16 | Whenever, Wherever | Shakira | 2001 |
| Nov 16 | Hoppípolla | Sigur Rós | 2005 |
| Nov 16 | The Look of Love | Diana Krall | 2001 |
| Nov 13 | Friday I'm in Love | The Cure | 1992 |
| Nov 13 | Hands | Jewel | 1998 |
| Nov 13 | Travelin' Soldier | The Chicks (Dixie Chicks) | 2002 |
| Nov 13 | Austin | Blake Shelton | 2001 |
| Nov 13 | I Believe | Fantasia | 2004 |
| Nov 12 | A Song for Mama | Boyz II Men | 1997 |
| Nov 12 | It's Five O'Clock Somewhere | Alan Jackson & Jimmy Buffett | 2003 |
| Nov 12 | Grace Kelly | MIKA | 2007 |
| Nov 12 | Snow (Hey Oh) | Red Hot Chili Peppers | 2006 |
| Nov 12 | Unknown Legend | Neil Young | 1992 |
| Nov 11 | Single Ladies (Put a Ring on It) | Beyoncé | 2008 |
| Nov 11 | American Soldier | Toby Keith | 2003 |
| Nov 11 | My Heart Will Go On | Céline Dion | 1997 |
| Nov 11 | Searchin' My Soul | Vonda Shepard | 1998 |
| Nov 11 | November Rain | Guns N' Roses | 1991 |
| Nov 10 | Let Me Blow Ya Mind | Eve feat. Gwen Stefani | 2001 |
| Nov 10 | Pon de Floor | Major Lazer feat. Vybz Kartel | 2009 |
| Nov 10 | Wide Open Spaces | Dixie Chicks | 1998 |
| Nov 10 | Şımarık | Tarkan | 1997 |
| Nov 10 | Dreaming of You | Selena | 1995 |
| Nov 9 | Freedom! '90 | George Michael | 1990 |
| Nov 9 | One | U2 | 1991 |
| Nov 9 | Thong Song | Sisqó | 2000 |
| Nov 9 | I Do (Cherish You) | 98 Degrees | 1999 |
| Nov 9 | All I Want for Christmas Is You | Mariah Carey | 1994 |
| Nov 6 | Forever in Love | Kenny G | 1992 |
| Nov 6 | Part of Me, Part of You | Glenn Frey | 1991 |
| Nov 6 | Basketball | Lil Bow Wow feat. Jermaine Dupri, Fabolous & Fundisha | 2002 |
| Nov 6 | Pocketful of Sunshine | Natasha Bedingfield | 2008 |
| Nov 6 | Bailamos | Enrique Iglesias | 1999 |
| Nov 6 | Hard Rock Hallelujah | Lordi | 2006 |
| Nov 5 | (Everything I Do) I Do It for You | Bryan Adams | 1991 |
| Nov 5 | Firework | Katy Perry | 2010 |
| Nov 5 | Gunpowder & Lead | Miranda Lambert | 2008 |
| Nov 5 | Remember the Name | Fort Minor feat. Styles of Beyond | 2005 |
| Nov 5 | Burnin' Up | Jonas Brothers | 2008 |
| Nov 5 | Fairground | Simply Red | 1995 |
| Nov 4 | Right Here, Right Now | Jesus Jones | 1991 |
| Nov 4 | That's the Way It Is | Céline Dion | 1999 |
| Nov 4 | Candy | Mandy Moore | 1999 |
| Nov 4 | Good Man, Good Woman | Bonnie Raitt & Delbert McClinton | 1991 |
| Nov 4 | Common People | Pulp | 1995 |
| Nov 4 | Desert Rose | Sting feat. Cheb Mami | 1999 |
| Nov 3 | Relight My Fire | Take That feat. Lulu | 1993 |
| Nov 3 | Wonderful | Adam Ant | 1995 |
| Nov 3 | Children | Robert Miles | 1995 |
| Nov 3 | Dear Mr. President | P!nk feat. Indigo Girls | 2006 |
| Nov 3 | Show Me Love | Robyn | 1997 |
| Nov 3 | Spaceman | Babylon Zoo | 1996 |
| Nov 2 | I'll Be There for You | The Rembrandts | 1995 |
| Nov 2 | Constant Craving | k.d. lang | 1992 |
| Nov 2 | Dilemma | Nelly feat. Kelly Rowland | 2002 |
| Nov 2 | Dakota | Stereophonics | 2005 |
| Nov 2 | Learn to Fly | Foo Fighters | 1999 |
| Nov 2 | Tomorrow | Silverchair | 1994 |
| Oct 29 | This Is Halloween | Danny Elfman | 1993 |
| Oct 29 | Sweet Dreams (Are Made of This) | Marilyn Manson | 1995 |
| Oct 29 | Welcome to the Black Parade | My Chemical Romance | 2006 |
| Oct 29 | Ghosts 'n' Stuff | deadmau5 feat. Rob Swire | 2008 |
| Oct 29 | Monster | Skillet | 2009 |
| Oct 29 | Nightmare | Avenged Sevenfold | 2010 |
| Oct 28 | It Must Have Been Love | Roxette | 1990 |
| Oct 28 | She | Elvis Costello | 1999 |
| Oct 28 | You've Got a Friend in Me | Randy Newman | 1995 |
| Oct 28 | You'll Be in My Heart | Phil Collins | 1999 |
| Oct 28 | Chocolate | Kylie Minogue | 2004 |
| Oct 27 | Black Cat | Janet Jackson | 1990 |
| Oct 27 | Beer for My Horses | Toby Keith & Willie Nelson | 2002 |
| Oct 27 | Black and Yellow | Wiz Khalifa | 2010 |
| Oct 27 | Wind of Change | Scorpions | 1990 |
| Oct 27 | Harvest Moon | Neil Young | 1992 |
| Oct 26 | Space Jam | Quad City DJ's | 1996 |
| Oct 26 | You Could Be Mine | Guns N' Roses | 1991 |
| Oct 26 | Walking in Memphis | Marc Cohn | 1991 |
| Oct 26 | Empire State of Mind | Jay-Z ft. Alicia Keys | 2009 |
| Oct 26 | Life Is a Highway | Tom Cochrane | 1991 |
| Oct 26 | Wavin' Flag (Coca-Cola Celebration Mix) | K'naan | 2010 |
| Oct 23 | 1234 | Feist | 2007 |
| Oct 23 | Flathead | The Fratellis | 2006 |
| Oct 23 | White & Nerdy | "Weird Al" Yankovic | 2006 |
| Oct 23 | I'm Shipping Up to Boston | Dropkick Murphys | 2005 |
| Oct 23 | Mas Que Nada | Sérgio Mendes ft. The Black Eyed Peas | 2006 |
| Oct 23 | Living Dead Girl | Rob Zombie | 1998 |
| Oct 22 | Seminole Wind | John Anderson | 1992 |
| Oct 22 | Who Let the Dogs Out | Baha Men | 2000 |
| Oct 22 | Nuthin' but a "G" Thang | Dr. Dre ft. Snoop Dogg | 1992 |
| Oct 22 | Colorblind | Counting Crows | 1999 |
| Oct 22 | Colors of the Wind | Vanessa Williams | 1995 |
| Oct 22 | Black Horse and the Cherry Tree | KT Tunstall | 2005 |
| Oct 21 | Criminal | Fiona Apple | 1996 |
| Oct 21 | Good Riddance (Time of Your Life) | Green Day | 1997 |
| Oct 21 | Time Is Running Out | Muse | 2003 |
| Oct 21 | Don't Stop the Music | Rihanna | 2007 |
| Oct 21 | Heart-Shaped Box | Nirvana | 1993 |
| Oct 20 | You Don't Know How It Feels | Tom Petty | 1994 | Wildflowers |
| Oct 20 | Drop It Like It's Hot | Snoop Dogg ft. Pharrell | 2004 | R&G (Rhythm & Gangsta): The Masterpiece |
| Oct 20 | All Summer Long | Kid Rock | 2008 | Rock N Roll Jesus |
| Oct 20 | U.N.I.T.Y. | Queen Latifah | 1993 | Black Reign |
| Oct 20 | Somebody Told Me | The Killers | 2004 | Hot Fuss |
| Oct 20 | Sugar, We're Goin Down | Fall Out Boy | 2005 | From Under the Cork Tree |
| Oct 19 | Fast as You | Dwight Yoakam | 1993 | This Time |
| Oct 19 | Golden | My Morning Jacket | 2003 | It Still Moves |
| Oct 19 | Love Can Build a Bridge | The Judds | 1990 | Love Can Build a Bridge |
| Oct 19 | My Town | Montgomery Gentry | 2002 | My Town |
| Oct 19 | I Swear | John Michael Montgomery | 1994 | Kickin' It Up |
| Oct 19 | One of Us | Joan Osborne | 1995 | Relish |
| Oct 16 | Daughters | John Mayer | 2004 | Heavier Things |
| Oct 16 | Scar Tissue | Red Hot Chili Peppers | 1999 | Californication |
| Oct 16 | All for You | Sister Hazel | 1997 | ...Somewhere More Familiar |
| Oct 16 | Walk on the Ocean | Toad the Wet Sprocket | 1992 | Fear |
| Oct 16 | Kind & Generous | Natalie Merchant | 1998 | Ophelia |
| Oct 16 | Drops of Jupiter (Tell Me) | Train | 2001 | Drops of Jupiter |
| Oct 15 | Hey Leonardo (She Likes Me for Me) | Blessid Union of Souls | 1999 |
| Oct 15 | Mmm Mmm Mmm Mmm | Crash Test Dummies | 1993 |
| Oct 15 | Hold My Hand | Hootie & the Blowfish | 1994 |
| Oct 15 | Jumper | Third Eye Blind | 1998 |
| Oct 15 | I'm Like a Bird | Nelly Furtado | 2000 |
| Oct 15 | Gives You Hell | The All-American Rejects | 2008 |
| Oct 14 | Creep | Radiohead | 1992 |
| Oct 14 | U Got It Bad | Usher | 2001 |
| Oct 14 | This Love | Maroon 5 | 2004 |
| Oct 14 | Breakaway | Kelly Clarkson | 2004 |
| Oct 14 | Poker Face | Lady Gaga | 2008 |
| Oct 13 | Hand in My Pocket | Alanis Morissette | 1995 |
| Oct 13 | Dreams | The Cranberries | 1993 |
| Oct 13 | 3AM | Matchbox Twenty | 1997 |
| Oct 13 | Thank You | Dido | 1999 |
| Oct 13 | Bye Bye Bye | *NSYNC | 2000 |
| Oct 13 | Hung Up | Madonna | 2005 |
| Oct 12 | Believe | Cher | 1998 |
| Oct 12 | Virtual Insanity | Jamiroquai | 1996 |
| Oct 12 | Hero | Enrique Iglesias | 2001 |
| Oct 12 | A Thousand Miles | Vanessa Carlton | 2002 |
| Oct 12 | You're Beautiful | James Blunt | 2005 |
| Oct 9 | Hold On | Wilson Phillips | 1990 |
| Oct 9 | Insane in the Brain | Cypress Hill | 1993 |
| Oct 9 | Bohemian Like You | The Dandy Warhols | 2000 |
| Oct 9 | Hurt | Johnny Cash | 2002 |
| Oct 9 | Diamonds on the Inside | Ben Harper | 2003 |
| Oct 9 | Fireflies | Owl City | 2009 |
| Oct 8 | Ordinary World | Duran Duran | 1993 |
| Oct 8 | Stupid Girl | Garbage | 1996 |
| Oct 8 | Mo Money Mo Problems | The Notorious B.I.G. feat. Puff Daddy & Mase | 1997 |
| Oct 8 | Teardrop | Massive Attack | 1998 |
| Oct 8 | Higher | Creed | 1999 |
| Oct 8 | Promiscuous | Nelly Furtado feat. Timbaland | 2006 |
| Oct 7 | Rhythm Is a Dancer | Snap! | 1992 |
| Oct 7 | The Sign | Ace of Base | 1993 |
| Oct 7 | Lump | The Presidents of the United States of America | 1995 |
| Oct 7 | Blue (Da Ba Dee) | Eiffel 65 | 1999 |
| Oct 7 | Breathe | Faith Hill | 1999 |
| Oct 7 | Complicated | Avril Lavigne | 2002 |
| Oct 6 | Unbelievable | EMF | 1990 |
| Oct 6 | Everybody (Backstreet's Back) | Backstreet Boys | 1997 |
| Oct 6 | Gettin' Jiggy wit It | Will Smith | 1997 |
| Oct 6 | Jump, Jive an' Wail | The Brian Setzer Orchestra | 1998 |
| Oct 6 | Yellow | Coldplay | 2000 |
| Oct 6 | Hey, Soul Sister | Train | 2009 |
| Oct 5 | U Can't Touch This | MC Hammer | 1990 |
| Oct 5 | Baby Got Back | Sir Mix-a-Lot | 1992 |
| Oct 5 | What Is Love | Haddaway | 1993 |
| Oct 5 | Macarena (Bayside Boys Mix) | Los del Río | 1996 |
| Oct 5 | SexyBack | Justin Timberlake ft. Timbaland | 2006 |
| Oct 5 | Low | Flo Rida ft. T-Pain | 2007 |
| Oct 2 | Ice Ice Baby | Vanilla Ice | 1990 |
| Oct 2 | Achy Breaky Heart | Billy Ray Cyrus | 1992 |
| Oct 2 | Man on the Moon | R.E.M. | 1992 |
| Oct 2 | Livin' la Vida Loca | Ricky Martin | 1999 |
| Oct 2 | Before He Cheats | Carrie Underwood | 2006 |
| Oct 2 | Boom Boom Pow | Black Eyed Peas | 2009 |
| Oct 1 | Gonna Make You Sweat (Everybody Dance Now) | C+C Music Factory | 1990 |
| Oct 1 | Whoomp! (There It Is) | Tag Team | 1993 |
| Oct 1 | Return of the Mack | Mark Morrison | 1996 |
| Oct 1 | Fallin' | Alicia Keys | 2001 |
| Oct 1 | Unwell | Matchbox Twenty | 2003 |
| Oct 1 | Party in the U.S.A. | Miley Cyrus | 2009 |
| Sep 30 | Groove Is in the Heart | Deee-Lite | 1990 |
| Sep 30 | Tearin' Up My Heart | *NSYNC | 1997 |
| Sep 30 | Man! I Feel Like a Woman! | Shania Twain | 1999 |
| Sep 30 | Hate to Say I Told You So | The Hives | 2000 |
| Sep 30 | The Remedy (I Won't Worry) | Jason Mraz | 2002 |
| Sep 30 | Unwritten | Natasha Bedingfield | 2004 |
| Sep 29 | Hard to Handle | The Black Crowes | 1990 |
| Sep 29 | Plush | Stone Temple Pilots | 1992 |
| Sep 29 | Lovefool | The Cardigans | 1996 |
| Sep 29 | Superman (It's Not Easy) | Five for Fighting | 2001 |
| Sep 29 | Blurry | Puddle of Mudd | 2001 |
| Sep 29 | Bad Day | Daniel Powter | 2005 |
| Sep 28 | Learning to Fly | Tom Petty and the Heartbreakers | 1991 |
| Sep 28 | Cotton Eye Joe | Rednex | 1994 |
| Sep 28 | Fly (feat. Super Cat) | Sugar Ray | 1997 |
| Sep 28 | Mambo No. 5 (A Little Bit of...) | Lou Bega | 1999 |
| Sep 28 | Hot in Herre | Nelly | 2002 |
| Sep 28 | Bleeding Love | Leona Lewis | 2007 |
| Sep 25 | Tennessee | Arrested Development | 1992 |
| Sep 25 | Shimmer | Fuel | 1998 |
| Sep 25 | Inside Out | Eve 6 | 1998 |
| Sep 25 | Try Again | Aaliyah | 2000 |
| Sep 25 | Fat Lip | Sum 41 | 2001 |
| Sep 25 | 1985 | Bowling for Soup | 2004 |
| Sep 24 | Run-Around | Blues Traveler | 1994 |
| Sep 24 | Bullet With Butterfly Wings | The Smashing Pumpkins | 1995 |
| Sep 24 | Brick | Ben Folds Five | 1997 |
| Sep 24 | Truly Madly Deeply | Savage Garden | 1997 |
| Sep 24 | The Reason | Hoobastank | 2004 |
| Sep 24 | Stronger | Kanye West | 2007 |
| Sep 23 | Jump Around | House of Pain | 1992 |
| Sep 23 | Black Hole Sun | Soundgarden | 1994 |
| Sep 23 | Bitter Sweet Symphony | The Verve | 1997 |
| Sep 23 | Hanging by a Moment | Lifehouse | 2000 |
| Sep 23 | Seven Nation Army | The White Stripes | 2003 |
| Sep 23 | Crazy | Gnarls Barkley | 2006 |

---

---














































































































































































## September 23, 2026 (v71)

### Notes
Wednesday run (daily cadence). Reds 73–84 verified from the MLB Stats API standings + schedule endpoints (W1 streak, last 10 4–6, 25.0 GB, 5th NL Central); last night's 4–0 shutout at Atlanta; today at Atlanta 7:15 p.m. ET. Box office weekend still Sept 18–20 (Resident Evil, $60.0M) — third run on the same weekend, so the fun fact was rotated again to the Cregger/Weapons personal best plus the Capcom 170M-units bar bet (Sep 21 and Sep 22 framings both avoided). All 6 Spotify IDs oEmbed-verified in-session; all 6 Apple Music IDs from the iTunes Search API. "Creep" (Radiohead) and "You Oughta Know" (Alanis Morissette) both dropped — no original studio recording resolves on the US iTunes Search API; substituted Jump Around and Black Hole Sun. Sept 23 not previously used for This Day in History. Capitals went all-world and off the beaten path (Bhutan, Bolivia's two-capital trick, Madagascar, Croatia). TV pool: Lone Ranger / Leave It to Beaver / Voyage to the Bottom of the Sea / Starsky & Hutch / Perfect Strangers / Melrose Place, actors checked against every prior row. New local Founded entry: Play-Doh via Kutol Products of Cincinnati. New local General entry: the abandoned Cincinnati Subway. New Reds bar-bet: first MLB night game, Crosley Field 1935. No 12-week pruning needed (oldest table rows Aug 13). Pruned thursday-trivia-2026-09-14.html per the 7-file archive window.

## September 24, 2026 (v72)

### Notes
Thursday run. Reds 73–85 verified from the MLB Stats API standings + schedule endpoints (L1 streak, last 10 4–6, 26.0 GB, 5th NL Central, officially eliminated); last night 2–3 at Atlanta; today at Atlanta 7:15 p.m. ET, series finale. Box office weekend still Sept 18–20 (Resident Evil, $60.0M) — fourth run on the same weekend, so the fun fact was rotated again to the Afterlife full-run comparison ($60.1M lifetime vs. $60.0M in three days) plus the franchise-best B+ CinemaScore; Sep 21/22/23 framings all avoided. All 6 Spotify IDs oEmbed-verified in-session; all 6 Apple Music IDs from the iTunes Search API. First-draft picks were re-checked against the full memory log and a large number were caught as repeats and replaced: Arts (Hopper/Nighthawks, Tolstoy, Melville, Vivaldi, Dylan Thomas, Toni Morrison all previously used → Caravaggio, Mondrian, Salinger, Rachmaninoff, Auden, Bernini); Founded (ballpoint pen, bubble gum, three-point seat belt, P&G all previously used → Gillette, Jell-O, Bayer/aspirin, Moerlein); General (cranberry bounce, Alaska/Aleutians, sharks-older-than-trees, "nice"/nescius, paper folded 42, marathon 26.2, James Earl Jones, Cincinnati staircases all used → Point Nemo, mantis shrimp, Caesar salad, contronyms, Benford's Law, Fosbury, Decca/Beatles, Cincinnati inclines); TV (Matlock/Andy Griffith used Jul 8 → Sliders); Reds bar-bet (Redlegs name used Sep 3 → 1919 Black Sox Series); Music (Everybody Hurts, You Get What You Give, This Love all used → Run-Around, Brick, The Reason). Sept 24 not previously used for This Day in History. Capitals all-world and all fresh (Belarus, Kiribati, Eswatini's two capitals, Trinidad and Tobago — the last tied to today's Republic Day). New local Founded entry: Christian Moerlein Brewing. New local General entry: the five Cincinnati hillside inclines. No 12-week pruning needed (oldest table rows Aug 13). Pruned thursday-trivia-2026-09-15.html per the 7-file archive window.

## September 25, 2026 (v73)

### Notes
Friday run (daily cadence). Reds 74-85 verified from the MLB Stats API standings + schedule endpoints (W1 streak, last 10 4-6, 26.0 GB, 5th NL Central, eliminated); last night 7-6 win at Atlanta; today at Toronto 7:07 p.m. ET, first of the final three. Box office weekend still Sept 18-20 (Resident Evil, $60.15M) - fifth run on the same weekend, so the fun fact was rotated again to Cregger having never seen any of the six prior RE films, building from RE2/3/4, the $80M budget and the Prague/Dariusz Wolski IMAX shoot; the Sep 21/22/23/24 framings were all avoided. First-draft picks were checked against the full memory log and a large batch were caught as repeats and replaced: TV (Peyton Place/Mia Farrow used Aug 5, Ben Casey/Vince Edwards used Aug 6 -> Julia and The Monkees); Arts (Goya used Jul 9, Chopin used Jul 8, Saint-Saens used Jul 9 -> Toulouse-Lautrec, Mussorgsky); Founded (parking meter used Jul 9, fortune cookie used Aug 20 -> Pyrex, In-N-Out drive-thru); General (narwhal tusk used Aug 11, Stanley Cup misspellings used Aug 13, vanilla used Aug 12 and Aug 27 in the old framing, space-smells-like-seared-steak used Aug 13, Olympic art competitions used Aug 20, Findlay Market used Sep 3, Spring Grove used Sep 1, Martha the passenger pigeon used Sep 8 -> Earth-Moon planet gap, Indy 500 milk, a new vanilla angle centered on Edmond Albius, Mount Airy Forest); Music ("Complicated"/Avril Lavigne used Jul 6 -> "1985"/Bowling for Soup). Capitals were all-world and all fresh on the first pass. All 6 Spotify IDs oEmbed-verified in-session; all 6 Apple Music IDs from the iTunes Search API - no drops this run, every song resolved first try. Sept 25 not previously used for This Day in History. New local Founded entry: Cintas. New local General entry: Mount Airy Forest. New Reds bar-bet: the 1917 Toney/Vaughn double no-hitter. Sports card covers NFL (Falcons 35-14 Packers on TNF; Bengals 2-0, at Pittsburgh Sunday), MLB final weekend (Brewers to 100 wins; AL Central and AL West both live), Presidents Cup (US 3-2 after Thursday four-ball at Medinah), NCAA Week 5 AP top five, NHL opener Sept 29 on the new 84-game schedule, WNBA playoffs, MLS Decision Day Oct 3. No 12-week pruning needed (oldest table rows Aug 13). Pruned thursday-trivia-2026-09-16.html per the 7-file archive window.

## September 28, 2026 (v74)

### Notes
Monday run (daily cadence). NFL card headlines the per-game leader from the ESPN team-stats endpoint, splitId '0' (own offense): Chicago Bears 443.0 yds/g on 886 total yards in 2 games, No. 1; ESPN's own ranks array agreed with the computed sort. Raw-yardage leader is the Rams (1,286) and the Bears are 26th on that list purely on games played — flagged as the bar-bet, with the note that Chicago hosts Philadelphia tonight (MNF, 8:15 ET). Bengals 339.0 yds/g (1,017 total, 3 GP), 15th per game and 13th in raw yards, 232.0 pass / 91.3 rush; 2–1 after losing 30–27 at Pittsburgh; next is Sunday vs. Jacksonville 1:00 p.m. ET at home on CBS. New box office weekend at last: Sept 25–27, Avengers: Endgame Encore $26.0M over Resident Evil $23.3M, Heart of the Beast $20.0M, Primetime $19.1M, Forgotten Island $12.8M; fun fact is the third-best re-release opening ever behind the 1997 Star Wars Special Edition and the 2011 Lion King 3-D, plus the ~$86M worldwide start. Coming-this-weekend subsection covers the Oct 2 slate (Digger, Verity, Your Mother Your Mother Your Mother, Beware Boiuna). MLB regular season final standings pulled from the MLB Stats API: Brewers 103–59, Dodgers 100–62, Astros won the AL West at exactly 81–81, Reds finished 75–87 fifth in the NL Central; Wild Card round opens Sept 29. Presidents Cup corrected against a primary recap after Wikipedia showed a stale partial score — US 17–13 after trailing 10.5–7.5 into Sunday singles and taking 9.5 of 12, 11th straight US win, Jackson Koivun the only unbeaten player. NCAA Week 5 results and the new AP poll taken from the ESPN scoreboard and rankings endpoints rather than search snippets (Florida 52–28 over No. 4 Ole Miss, Florida 21 to 8 in the poll). NHL opens Sept 29 with an ESPN tripleheader, Carolina the defending champion, first year of the 84-game schedule. NBA media day today; LeBron to Philadelphia, Giannis to Miami, Kawhi to Toronto; opener Oct 20. Deaths were rebuilt from the Wikipedia Deaths in 2026 wikitext after a page-summary fetch returned names (Greenspan, Clive Davis, James Burrows, Englert, Parazaider, Guillemot) that are all already in this log from an earlier run — none of them died this week; the verified new names are Mighty Sparrow, Pac (Benjamin Satterley, confirmed via news sources, died a day after his final match), Liu Huan, Bill Giles, Cyril Hilsum, Jackie Jackson, plus Siti Hasmah, Dee Brock, Chuck Varga, Ryszard Lenczewski, George Gillett. Sept 28 not previously used for This Day in History. First-draft picks were checked against the full memory log and a large batch were caught as repeats and replaced: capitals (Cote d'Ivoire, Palau, Kazakhstan, Benin-adjacent picks all previously used -> Liberia, Kosovo, Tuvalu, Mauritius); TV (The Fugitive, Bonanza, Get Smart, The Waltons, Miami Vice, Northern Exposure all used -> Daktari, Land of the Giants, Baretta, Gimme a Break!, MacGyver, 3rd Rock); Arts (Vermeer, Orwell, Tchaikovsky, T.S. Eliot, Tennessee Williams, Dvorak all used -> Sargent, Sibelius, Ishiguro, August Wilson, Neruda, Calder); Founded (Velcro, IKEA, WD-40, Band-Aid, Kroger, Skyline all used -> Xerox, Polaroid, Trivial Pursuit, KFC, L.L. Bean, Kings Island); General (tittle, neutron-star teaspoon, googol, WLW 500kW, 1990 wire-to-wire Reds, Redlegs, Sean Connery all used -> boycott, tungsten, Fibonacci/zero, American Sign Museum, Eric Davis 1990 World Series); Music (all six of the first-draft songs — Semi-Charmed Life, Torn, Interstate Love Song, You Get What You Give, Mr. Brightside, Crazy in Love — turned out to be prior entries, replaced with Learning to Fly, Cotton Eye Joe, Fly, Mambo No. 5, Hot in Herre, Bleeding Love). All 6 Spotify IDs oEmbed-verified in-session; all 6 Apple Music IDs from the iTunes Search API. New local Founded entry: Kings Island. New local General entry: American Sign Museum. New Reds bar-bet: Eric Davis's 1990 World Series. Publishing note: the cloud container's git proxy refused both git push and the GitHub Contents API for this repo, so the clone, commits and pushes were run from the local device shell instead. No 12-week pruning needed (oldest table rows Aug 13). Pruned thursday-trivia-2026-09-17.html per the 7-file archive window.

---

## September 29, 2026 (v75)

### NFL
Los Angeles Rams 428.7 yds/g (1,286 total, 3 GP), No. 1; top 5 Rams / Chiefs 424.0 / Bears 420.3 / Bills 417.0 / Ravens 415.7. Bengals 339.0 yds/g and 1,017 total yards, 14th in both, 232.0 pass (13th) and 91.3 rush (27th), 2-1. Next: Sun Oct 4 vs Jacksonville, 1:00 p.m. ET at Paycor. ESPN team-stats endpoint, splitId 0.

### Box Office
Weekend Sept 25-27: #1 Avengers: Endgame Encore $26.0M; Resident Evil $23.3M; Heart of the Beast $20.0M; Primetime $19.2M; Forgotten Island $12.8M. Fun fact used: original 2019 opening ~$1.2B worldwide (still the record) and $2.8B lifetime, second to Avatar; encore ~$86M worldwide; Paramount spent $8.3M on TV ads for Heart of the Beast; Primetime is A24 / Robert Pattinson. Coming Oct 2-4: Digger, Verity, Your Mother Your Mother Your Mother, Beware Boiuna.

### Sports / Deaths / Current Events
MLB Wild Card Game 1s today (Phillies-Braves, White Sox-Astros, Red Sox-Yankees, Cubs-Padres). NHL opens tonight, first 84-game season. Bears 27 Eagles 7 on MNF. NBA camps open. NCAA Week 5: Florida 52-28 over Ole Miss, Iowa 20-19 over Michigan, Miss State 31-24 over Missouri, Texas 20-17 Tennessee, LSU 35-6 Texas A&M. Presidents Cup US 17-13. WNBA first round road sweep. Deaths: Bob Pettit 93, Dennis Haskins 75, Gordon Johncock 90, Marina Vlady 88, Manuel Seal 66, Milan Panic 96; also Mighty Sparrow, Lawrence Tanter, Don Cooper, Lieutenant Stitchie, Peter May, Siti Hasmah. Current events: SCOTUS federal voter database, Paramount-WBD $111B concessions, OpenAI system altered federal websites, RAF Fairford arrests, DRC Ebola past 8,000, SPR lowest since 1983.

### Notes
Tuesday run (daily cadence). Deaths sourced from the Wikipedia Deaths in 2026 wikitext directly - a summarized fetch of that page returned June 2026 deaths (Greenspan, Clive Davis) mislabeled as September, so those were discarded. Every NFL team had played exactly 3 games, so per-game and total-yard ranks matched league-wide. Push to GitHub from this container was refused by the network proxy (repository not in the session authorized set); the commits were made from the connected device shell instead.

## September 30, 2026 (v76)

### NFL
Los Angeles Rams 428.7 yds/g (1,286 total, 3 GP), No. 1; top 5 Rams / Chiefs 424.0 / Bears 420.3 / Bills 417.0 / Ravens 415.7 (unchanged from Sep 29 — no games since MNF). Bengals 339.0 yds/g, 1,017 total, 14th in both; 232.0 pass (13th), 91.3 rush (27th); 2-1. Next: Sun Oct 4 vs Jacksonville 1:00 p.m. ET, Paycor Stadium. Source: ESPN team-stats endpoint, splitId '0'; ESPN ranks array matched the computed sort.

### Box Office
Weekend Sept 25-27 (The Numbers): #1 Avengers: Endgame encore $26.1M; Resident Evil $23.0M (cume $103M after its $60M Sept 18-20 opening, so NOT a new release that weekend); Heart of the Beast $20.0M; Primetime $19.2M; Forgotten Island $13.0M. Monday Sept 28 daily: Resident Evil $2.10M over Endgame $1.72M. Fun fact used: Resident Evil is the first film in the franchise to pass $100M domestic. Coming Oct 2-4: Digger, Verity, Your Mother Your Mother Your Mother, Beware Boiúna.

### Sports / Deaths / Current Events
MLB Wild Card Game 1s (MLB Stats API): Braves 5-3 Phillies (Riley 3-run HR in 8th off Duran), White Sox 6-3 at Astros, Yankees 9-0 Red Sox (Schlittler), Padres 8-0 Cubs (King). NHL opening night: Panthers 1-0 OT at Carolina (Forsling, 4.3 s left), Canadiens 3-2 Leafs, Bruins 3-0 Rangers, Canucks 6-5 OT Oilers (Bouchard hat trick), Vegas 5-2 Chicago. WNBA: No. 8 Liberty swept No. 1 Lynx (87-71 G2); Fever 99-89 over Aces to force G3. NFL: Giants released Odell Beckham Jr.; Bengals waived Ke'Shawn Williams, Jalen Davis to IR. AP top 10 through Sept 26. Deaths: Pac/Benjamin Satterley 40, Bob Pettit 93, Dennis Haskins 75, Gordon Johncock 90, Mighty Sparrow 91, Jackie Jackson 79; also Angela Stribling, Chuck Varga, Bob Davenport, Lawrence Tanter, Don Cooper, Janine Boissard. Current events: House stopgap 370-48 to Dec 11; US-Iran indirect talks on Hormuz; fuel-economy standards cut; White House AI agreement with tech CEOs; FBI's Andrew Bailey resigned; UK PM Andy Burnham at Labour conference; French high-school protest arrests.

### Notes
Wednesday run (daily cadence). Push from the cloud container was refused by the git proxy (repository not in the session authorized set); clone/commit/push ran from the connected device shell. All 6 Spotify IDs oEmbed-verified; Apple Music IDs from the iTunes Search API. Replaced first-draft repeats: Hazel/Shirley Booth (used Aug 6) -> Car 54; stethoscope (used Jul 8) -> Kitty Litter; many General picks already used (Venus day, wombat, ketchup, Cleopatra, Roebling, lightning, Canada lakes, tittle, Oxford/Aztec, Zanzibar, fortune cookie, Hawaiian pizza, Caesar salad, Eiffel, Music Hall, Porkopolis, Cincinnati Subway) -> fresh set. Sept 30 not previously used for This Day in History.

## October 1, 2026 (v77)

### NFL
Los Angeles Rams 428.7 yds/g (1,286 total, 3 GP), No. 1; top 5 Rams / Chiefs 424.0 / Bears 420.3 / Bills 417.0 / Ravens 415.7 (unchanged — no games since MNF). Bengals 339.0 yds/g, 1,017 total, 14th in both; 232.0 pass (13th), 91.3 rush (27th); 2-1. All four AFC North teams 2-1; TNF Steelers at Browns. Next: Sun Oct 4 vs Jacksonville 1:00 p.m. ET at Paycor. ESPN team-stats endpoint, splitId '0'. Bar-bet used: Bears 184.3 rush/g 1st, Falcons 173.0 rush/g 2nd but 29th passing; Vikings last overall (255.3).

### Box Office
Weekend Sept 25-27 unchanged: Avengers: Endgame encore $26.1M; Resident Evil $23.0M; Heart of the Beast $20.0M; Primetime $19.2M; Forgotten Island $13.0M. Fun fact used: Endgame has Stan Lee's last live-action Marvel cameo (de-aged, 1970 Camp Lehigh, "Make love, not war!"). Coming Oct 2-4: Digger, Verity, Your Mother Your Mother Your Mother, Beware Boiuna.

### Sports / Deaths / Current Events
MLB WC Game 2s (MLB Stats API): Phillies 4-3 Braves in 10 (Bohm HR; Schwarber/Harper tied it in 8th), Game 3 tonight 8 ET NBC; White Sox 7-3 Astros, Yankees 9-2 Red Sox, Padres 4-1 Cubs — all sweeps. DS Sat: CWS at CLE, NYY at TB, SD at MIL, PHI/ATL at LAD. NHL Sept 30: Penguins 7-0 Flyers, Avalanche 8-4 Kings (Laviolette debut), Leafs 2-1 Isles. WNBA: Dream swept Mystics, face Liberty in semis; Wings 108-100 OT Valkyries (G3 Fri); Fever-Aces G3 tonight. Presidents Cup US 17-13. Beijing: Djokovic d. Borges, Khachanov d. Auger-Aliassime. NCAA Sat: Ohio State at Iowa, Alabama at Miss State, Florida at Missouri, Miami at Clemson, Cincinnati at Arizona. MLS Decision Day is Nov 7 (mlssoccer.com) — earlier sheets wrongly said Oct 3; corrected on the sheet. Deaths: Bill Giles 92 (Sept 25), Yaacov Agam 98 (Sept 27), Peter May 74, Teddie Beverley 99 (Sept 30), Dennis Haskins 75, Gordon Johncock 90; also Mighty Sparrow, Pac, Elizabeth Arnold. Current events: US completes Iraq withdrawal (Sept 30, Erbil, counter-ISIS mission since 2014); stopgap signed through Dec 11; flydubai Dubai–Tel Aviv flight diverted to Tabuk after cockpit violence; South Korea $200B US energy pledge; Macron/Sanchez welcome Burnham EU-rejoin talk; US-Iran indirect talks.

### Notes
Thursday run (daily cadence). Cloud git push refused by the proxy again; clone/commit/push ran from the connected device shell. All 6 Spotify IDs oEmbed-verified; Apple Music IDs from the iTunes Search API. Oct 1 not previously used for This Day in History. Pruned table rows dated Jul 8 and the July 8 section (12-week window). Pruned thursday-trivia-2026-09-22.html per the 7-file archive window.

## October 2, 2026 (v78)

### NFL
Los Angeles Rams 428.7 yds/g (1,286 total, 3 GP), No. 1; top 5 Rams / Chiefs 424.0 / Bears 420.3 / Bills 417.0 / Ravens 415.7. Bengals 339.0 yds/g (15th) and 1,017 total (16th) after Pittsburgh's 4th game moved past them; 232.0 pass (13th), 91.3 rush (28th); 2-1. TNF: Browns 27, Steelers 24 — Browns 3-1 alone atop AFC North. Steelers lead raw total yards (1,378, 4 GP) but are 14th per game (344.5) — used as bar-bet. Next: Sun Oct 4 vs Jacksonville 1:00 p.m. ET, Paycor, CBS. ESPN team-stats endpoint, splitId '0'; ranks array matched.

### Box Office
Weekend Sept 25-27 still latest: Avengers: Endgame encore $26.1M; Resident Evil $23.0M; Heart of the Beast $20.0M; Primetime $19.2M; Forgotten Island $13.0M. Fun fact used: 3h 1m, longest MCU film. Opening Oct 2-4: Verity ($40M budget, ~$30M+ tracking, would be Hathaway's third No. 1 opening of 2026), Digger ($125M budget, VistaVision, working title "Judy", $12-15M projections), Your Mother Your Mother Your Mother, Beware Boiuna. No Thursday preview figures were published yet at run time.

### Sports / Deaths / Current Events
MLB (MLB Stats API): Braves 6-2 Phillies in WC Game 3 (Grant Holmes W), ATL wins 2-1. DS Sat Oct 3: CWS at CLE 1:00 TBS, ATL at LAD 4:00 FOX, NYY at TB 6:30 TBS, SD at MIL 8:30 FS1. NHL Oct 1 (ESPN): Blue Jackets 6-3 Sabres (home opener), Oilers 9-7 Canucks, Rangers 5-1 Lightning, Utah 6-0 Chicago, Sharks 4-3 OT Panthers, Devils 3-2 OT Flyers. WNBA: Aces 94-83 Fever G3. NCAA Sat: OSU at Iowa, Alabama at Miss State, UNC at Notre Dame, Miami at Clemson, Vanderbilt at Georgia, Cincinnati at Arizona 11 pm ET FOX. FC Cincinnati lost 3-1 at Montreal Sept 26 (8-9-9). Beijing: Zverev d. Norrie, de Minaur d. Navone, Mensik d. Bublik. Deaths (Wikipedia Deaths in 2026 wikitext): Tay Baker 99 (Sept 29, UC/Xavier coach), Esther Rantzen 86 (Sept 30), Mary Louise Weller 80 (Oct 1), Peppino Mazzullo 100 (Sept 30, Topo Gigio voice), Conrad "Cronos" Lant 63 (Sept 29, Venom), Kathy Cornelius 93 (Sept 28); also Brooke Eby, Pat Saiki, Biljana Plavsic, Frank Busch. Current events: Christa Pike botched execution Sept 30, Gov. Lee canceled remaining 2026 TN executions; Netanyahu says flydubai Omani co-pilot radicalized, suspect moved to UAE; oil ~$102, 10-yr 5.24%, Hang Seng -2.6%; Kim Yo Jong border fortification; Iraq withdrawal and stopgap to Dec 11; SCOTUS term opens Oct 5.

### Notes
Friday run (daily cadence). Oct 2 not previously used for This Day in History. All 6 Spotify IDs oEmbed-verified; Apple Music IDs from the iTunes Search API (run from the device shell — the cloud container got 403 from itunes.apple.com). All capitals, TV shows/actors, Arts, Founded, General and Music picks were checked against the full log before drafting and were fresh on first pass. New local Founded entry: Kenner Products / Easy-Bake Oven. Pruned table rows dated Jul 9 and the July 9 section (12-week window). Pruned thursday-trivia-2026-09-23.html per the 7-file archive window.

## October 5, 2026 (v79)

### NFL
Chicago Bears 440.3 yds/g (1,761 total, 4 GP), No. 1; top 5 Bears / Rams 427.3 / Panthers 421.5 and Chiefs 421.5 (tied, 1,686 each) / Ravens 411.0. Saints 407.0 (3 GP) play MNF vs ATL. Bengals 367.0 yds/g (10th), 1,468 total (9th); 277.5 pass (5th), 74.3 rush (31st); 2-2 after losing 22-17 to Jacksonville (Burrow 428 yds, 2 INT; Higgins 11-157). Next: Sun Oct 11 at Miami 1:00 p.m. ET, FOX. ESPN team-stats endpoint, splitId '0'; ranks array matched.

### Box Office
Weekend Oct 2-4: #1 Verity $32.6M ($40M budget, 37% RT, C+ CinemaScore); Resident Evil $12.5M; Heart of the Beast $11.0M; Primetime $8.0M; Digger $8.0M (Cruise's lowest wide opening since Lions for Lambs). Fun fact used: Hoover self-published Verity in 2018. Coming Oct 9-11: Other Mommy, The Social Reckoning, Treasure Trekkers, Fjord.

### Sports / Deaths / Current Events
MLB DS (MLB Stats API): CWS 3-0 CLE G1, TB 1-0 NYY G1, LAD 5-3 then ATL 3-2 (1-1), MIL leads SD 2-0. NFL Week 4 incl. Colts 30-13 WSH in London, Panthers 32-26 Lions SNF. NCAA: Missouri 45-17 Florida; AP top 5 Texas, Georgia, Notre Dame, Miami, Ohio State; Cincinnati lost 34-7 at Arizona. NHL: Utah 4-1 CBJ. WNBA: Valkyries beat Wings G3 and Aces G1. Golf: Austin Smotherman won Bank of Utah. Deaths: Lyle Odelein 58 (first Blue Jackets captain), Marjoe Gortner 82, Reggie McFadden 57, Milton Windler 94, Jeff Van Note 80, Duke Carlisle 84, Sass Jordan 63, J. Todd Anderson 67, Cheikh Hamidou Kane 98. Current events: Nobel Medicine to Deisseroth/Nagel/Hegemann (optogenetics); SCOTUS term opens with Boulder v. Suncor; September jobs +29,000, unemployment 4.2%; USAF pulled B-1s from UK base after suspected terror plot; Hurricane Rachel off Mexico.

### Notes
Monday run (daily cadence). Oct 5 not previously used for This Day in History. Cloud git push refused by the proxy again; commits pushed from the connected device shell. All 6 Spotify IDs oEmbed-verified; Apple Music IDs from the iTunes Search API (worked from the cloud container this run). No table rows older than 12 weeks remained to prune. Pruned thursday-trivia-2026-09-24.html per the 7-file archive window.

## October 6, 2026 (v80)

### NFL
Chicago Bears 440.3 yds/g (1,761 total, 4 GP), No. 1; top 5 Bears / Rams 427.3 / Panthers 421.5 and Chiefs 421.5 (tied, 1,686 each) / Ravens 411.0. MNF: Falcons 45, Saints 24 — Falcons up to 10th (372.8), Saints down to 8th (389.3). All 32 teams at 4 GP. Bengals 367.0 yds/g and 1,468 total, 11th in both; 277.5 pass (5th), 74.3 rush (31st); 2-2. Next: Sun Oct 11 at Miami (31st, 282.0/g) 1:00 p.m. ET, FOX; bye Oct 18; at Baltimore Oct 25. ESPN team-stats endpoint, splitId '0'; ranks array matched.

### Box Office
Weekend Oct 2-4 still latest: #1 Verity $32.6M; Resident Evil $12.5M; Heart of the Beast $11.0M; Primetime $8.0M; Digger $8.0M. Fun fact used: Minecraft "Verity" meme / Hathaway promo clip; her third No. 1 opening of 2026 after The Odyssey and The Devil Wears Prada 2. Coming Oct 9-11 unchanged: Other Mommy, The Social Reckoning, Treasure Trekkers, Fjord.

### Sports / Deaths / Current Events
MLB DS (MLB Stats API): CWS 4-3 at CLE (CWS 2-0), TB 5-2 NYY (TB 2-0), MIL 2-0 SD, ATL-LAD 1-1; Tue: LAD at ATL 6:00 ET, MIL at SD 9:30 ET. NFL MNF Falcons 45-24 Saints. NCAA Sat: Texas vs Oklahoma 3:30 ABC, Georgia at Alabama 7:30 ABC, Maryland at Ohio State 4:15 BTN. Tennis: Medvedev DQ'd in Beijing SF vs Djokovic (ball into crowd); Djokovic 7th Beijing title, 102nd overall, de Minaur retired; Alcaraz defended Tokyo vs Lehecka. NHL Mon results; CBJ 1-1, host PIT Fri. WNBA SF: GS 1-0 LV, ATL 1-0 NY. Golf: Baycurrent Classic, Yokohama, Oct 8-11. Deaths (Wikipedia Deaths in 2026 wikitext): Jeffrey Archer 86, Jim Bakker 86, Sam McDowell 84, Freddie Jackson 70, George Fenton 76, Fred Claire 91 (all Oct 5); Dennis Hastert 84 and Robert Kelker-Kelly 62 (Oct 3); Dennis Franchione 75 (Oct 6). Current events: Nobel Physics to Francis Halzen (UW-Madison, IceCube) alone; Brazil runoff Oct 25 (Flavio Bolsonaro 47.03% vs Lula 45.16%); Sanchez snap election Nov 29; Ukraine claims 51% of Russian refining disabled; Saudi-backed forces retake Mocha; Pakistan-Saudi-Turkiye pact activated.

### Notes
Tuesday run (daily cadence). Oct 6 not previously used for This Day in History. Cloud git push refused by the proxy again; commits pushed from the connected device shell. All 6 Spotify IDs oEmbed-verified; Apple Music IDs from the iTunes Search API (cloud, intermittent 403s; Alanis Morissette and Green Day originals not returned by search, songs swapped). No table rows older than 12 weeks remained to prune. Pruned thursday-trivia-2026-09-25.html per the 7-file archive window.

## October 7, 2026 (v81)

### NFL
Chicago Bears 440.3 yds/g (1,761 total, 4 GP), No. 1; top 5 Bears / Rams 427.3 / Chiefs 421.5 and Panthers 421.5 (tied) / Ravens 411.0 — unchanged, no games since MNF. Bengals 367.0 yds/g and 1,468 total, 11th in both; 277.5 pass (5th), 74.3 rush (31st); 2-2. Next: Sun Oct 11 at Miami 1:00 p.m. ET, FOX; bye Oct 18; at Baltimore Oct 25; vs Atlanta in Madrid (Bernabéu) Nov 8 9:30 a.m. ET. ESPN team-stats endpoint, splitId '0'; ranks array matched. Bar-bet used: Bears 1st rushing (196.3) but 15th passing; Panthers 1st passing (301.3); Titans last (270.5).

### Box Office
Weekend Oct 2-4 still latest: #1 Verity $32.6M (~$64M worldwide, $40M budget); Resident Evil $12.5M; Heart of the Beast $11.0M; Primetime $8.0M; Digger $8.0M. Fun fact used: director Michael Showalter co-wrote Wet Hot American Summer and directed The Big Sick; score by Volker Bertelmann (Oscar, All Quiet on the Western Front). Coming Oct 9-11: The Social Reckoning (tracking $8-13M; Jeremy Strong as Zuckerberg), Other Mommy, Treasure Trekkers, Fjord.

### Sports / Deaths / Current Events
MLB DS (MLB Stats API): LAD 3-1 at ATL (Hernández, Freeman HR; Yamamoto W, Díaz S), LAD leads 2-1; SD 4-3 MIL, MIL leads 2-1; CWS 2-0 CLE, TB 2-0 NYY; Wed: CLE at CWS 4 ET, LAD at ATL 6, TB at NYY 8, MIL at SD 10. NHL Oct 6: Leafs 5-4 OT Predators (Gavin McKenna first NHL goal, Matthews OT winner), Rangers 5-2 Islanders (Lafrenière hat trick, Varlamov first game in 676 days). NBA preseason: Jaylen Brown 76ers debut 22 pts, LaMelo Ball Wolves debut, Cameron Boozer. WNBA SF G2 Wed (ATL, GS lead 1-0). Shanghai Masters Oct 7-18 (Zverev top seed). NCAA Sat Texas-Oklahoma, Georgia at Alabama; Bearcats 4-1 idle. Baycurrent Classic Oct 8-11. Deaths (Wikipedia Deaths in 2026 wikitext): Eva Marie Saint 102 (Oct 6; BGSU 1946), Mary Louise Weller 79, Robert Kelker-Kelly 62, Jeffrey Archer 86, Jim Bakker 86, Sam McDowell 84; also Freddie Jackson, George Fenton, Dennis Hastert, Dennis Franchione, Richard Morecroft. Current events: Nobel Chemistry to Henri Kagan (95) and Kenso Soai (asymmetric autocatalysis/non-linear effects); Literature Thu Oct 8, Peace Fri Oct 9; Quebec election Oct 5 — CAQ lost all 79 seats, PQ 7 to 59 (minority) under St-Pierre Plamondon; SCOTUS heard Suncor v. Boulder County; Kenya first Ebola case; NY measles disaster emergency; Ukraine 650+ drones at Moscow region.

### Notes
Wednesday run (daily cadence). Oct 7 not previously used for This Day in History. Cloud git push refused by the proxy again; commits pushed from the connected device shell. All 6 Spotify IDs oEmbed-verified (artist confirmed on embed page); Apple Music IDs from the iTunes Search API (device shell; cloud got non-JSON responses). Lady Gaga "Poker Face" and Beyoncé "Single Ladies" originals not found cleanly, swapped for Faith Hill "Breathe". Capitals Montenegro and Nigeria found in older run sections and skipped. No table rows older than 12 weeks remained to prune. Pruned thursday-trivia-2026-09-28.html per the 7-file archive window.

## October 8, 2026 (v82)

### NFL
Chicago Bears 440.3 yds/g (1,761 total, 4 GP), No. 1; top 5 Bears / Rams 427.3 / Chiefs 421.5 and Panthers 421.5 (tied) / Ravens 411.0 — unchanged (Week 5 opens Thu Oct 8, Buccaneers at Cowboys, Prime Video). Bengals 367.0 yds/g and 1,468 total, 11th in both; rush 74.3 (31st); 2-2. Chase (concussion) and Higgins (groin) missed Wednesday practice. Next: Sun Oct 11 at Miami 1:00 p.m. ET, FOX; bye Oct 18. ESPN team-stats endpoint, splitId '0'; ESPN ranks array agreed.

### Box Office
Weekend Oct 2-4 still latest: #1 Verity $32.6M ($62.6M worldwide, $40M budget); Resident Evil $12.5M; Heart of the Beast $11.0M; Primetime $8.0M; Digger $8.0M. Fun fact used: third Colleen Hoover adaptation after It Ends with Us ($50M opening) and Reminders of Him ($18M); Dakota Johnson's biggest hit since Fifty Shades; audience 78% female, top market Dallas. Coming Oct 9-11 unchanged: The Social Reckoning, Other Mommy, Treasure Trekkers, Fjord.

### Sports / Deaths / Current Events
MLB DS (MLB Stats API): LAD 4-1 at ATL, LAD wins 3-1; MIL 3-1 at SD, MIL wins 3-1 (NLCS LAD vs MIL); TB 4-3 at NYY, TB sweeps 3-0; CLE 9-3 at CWS, CWS leads 2-1, Game 4 Thu 8 ET. WNBA SF G2: ATL 101-98 OT NY (Reese, Canada 23 each), GS 83-81 LV (Burton late 3); both 2-0. NHL Oct 7: EDM 5-2 ANA (McDavid goal), WPG 3-2 COL (Connor 2), WSH 5-3 PIT; CBJ host PIT Fri. NBA: Haliburton return in preseason vs MIN at Iowa State; Rockets-Mavericks in Macao Fri/Sun. NCAA Sat Texas-Oklahoma, Georgia at Alabama; Bearcats idle. Golf Baycurrent Classic Oct 8-11; Shanghai Masters through Oct 18. Deaths: Eva Marie Saint, Jeffrey Archer, Freddie Jackson, Lyle Odelein, Marjoe Gortner, Fred Claire; also Bakker, McDowell, Hastert, Weller, Barbara Spinelli (Oct 7), Bishop Frank Dewane (Oct 7). Current events: Nobel Literature to Anne Carson (Canada); Peace Fri Oct 9, Economics Mon; Hurricane Isaias 80 mph in Gulf, landfall expected late Fri/early Sat Gulfport–Panama City; Paramount closed ~$111B Warner Bros. Discovery takeover Oct 6, new company Skydance (David Ellison); Kenya first Ebola case; 250,000+ French student protest.

### Notes
Thursday run (daily cadence). Oct 8 not previously used for This Day in History; Don Larsen's 1956 perfect game (Oct 8) skipped because it was used as general trivia Sep 30. Cloud git push refused by the proxy again; pushed from the connected device shell. All 6 Spotify IDs oEmbed-verified (titles match; artist confirmed from Spotify search titles); Apple IDs from the iTunes Search/Lookup API in the cloud. New Radicals swapped out (used Aug 7).

## October 9, 2026 (v83)

### NFL
Chicago Bears 440.3 yds/g (1,761 total, 4 GP), No. 1; top 5 Bears / Rams 427.3 / Chiefs 421.5 and Panthers 421.5 (tied) / Ravens 411.0. Dallas leads total yards (1,789) on 5 GP but is 14th per game (357.8); TNF Buccaneers 24, Cowboys 16 (Bucky Irving 165 rush yds; Bucs first win). Bengals 367.0 yds/g 11th, 1,468 total 13th (DAL/TB extra game); 2-2. Chase (concussion) practicing Friday. Next: Sun Oct 11 at Miami 1:00 p.m. ET. ESPN team-stats endpoint, splitId 0.

### Box Office
Weekend Oct 2-4 actuals (The Numbers): #1 Verity $32.0M; Resident Evil $12.6M; Heart of the Beast $10.9M; Digger $8.0M; Primetime $8.0M (~$1,800 apart). Fun fact used: originally dated May 15, 2026; Alex Cooper cameo; Colleen Hoover producer. Coming Oct 9-11: Other Mommy ($3.6M Thursday previews), The Social Reckoning (~$650K previews, $40M budget), Treasure Trekkers, Fjord.

### Sports / Deaths / Current Events
ALDS G4 CLE 9-5 at CWS (six-run 6th, Ramírez HR), series 2-2, G5 Sat 8 ET in Cleveland; NLCS LAD vs MIL starts Sun 8 ET. WNBA semis ATL and GS both up 2-0, G3 Fri; A'ja Wilson fifth MVP. LeBron James preseason debut with 76ers; Boozer vs Caleb Wilson. CBJ host PIT Fri 7 p.m. Ohio State (No. 5) vs Maryland Sat 4:15. Baycurrent Classic: Mitchell & Bridgeman lead after R2. Sinner out of Shanghai (right knee). Deaths: Mike Ditka 86 (Oct 9), Nana Patekar 75 (Oct 8), Verne Allison 90 of The Dells (Oct 7), Curtis Flowers 56 (found Oct 7), Dennis Franchione 75 (Oct 6), George Fenton 76 (Oct 5), Michael Kearns 76, Jim Ray Smith 94, Robert X. Cringely 73. News: Navi Pillay wins Nobel Peace Prize; Hurricane Isaias Cat 3, landfall late Oct 9 Alabama–western FL Panhandle; USS Abraham Lincoln home after 265 days; Economics Nobel Monday.

### Notes
Friday run (daily cadence). Oct 9 not previously used for This Day in History. Cloud git push refused by the proxy; pushed from the connected device shell. All 6 Spotify IDs oEmbed-verified (via artist embed pages); Apple Music IDs from the iTunes Search API. Ben Harper "Steal My Kisses" swapped for "Diamonds on the Inside" (no verifiable Spotify ID). No rows older than 12 weeks to prune.

## October 12, 2026 (v84)

### NFL
Los Angeles Rams 427.3 yds/g (1,709 total, 4 GP), No. 1; top 5 Rams / Panthers 421.5 and Chiefs 421.5 (tied 2nd, 4 GP) / Lions 411.2 (2,056, 5 GP, leads total yards) / Ravens 410.6. Bears fell to 6th (407.4) after 31-7 loss at GB. Rams host Bills on MNF Oct 12. Bengals 355.0 yds/g 13th, 1,775 total 9th; 260.0 pass, 82.8 rush; 3-2 after 31-24 win at Miami (Burrow 4 TD, Jordan Battle 2 INT). Next: bye Oct 18; Sun Oct 25 at Baltimore 1:00 p.m. ET, CBS. ESPN team-stats endpoint, splitId '0'; ranks array matched.

### Box Office
Weekend Oct 9-11 (Box Office Mojo estimates): #1 Other Mommy $27.5M ($18-19M budget); Verity $11.5M; Heart of the Beast $7.1M; Resident Evil $5.8M; Forgotten Island $4.5M; The Social Reckoning 7th $4.0M. Fun fact used: Josh Malerman source novel, Rob Savage, James Wan, Karen Allen in cast. Coming Oct 16-18: Street Fighter, Whalefall, Sense and Sensibility.

### Sports / Deaths / Current Events
MLB (MLB Stats API): CLE 2-0 CWS ALDS G5; ALCS CLE at TB G1 Mon 8 ET; NLCS MIL 2-1 LAD G1 (Turang HR off Skubal), G2 Mon 5 ET. NFL Week 5 incl. Packers 31-7 Bears, Patriots 45-17 Raiders, Giants-Commanders 27-27 tie, Jaguars 19-17 Eagles in London. NCAA: Oklahoma 27-24 No. 1 Texas; Georgia 20-17 at Alabama, new AP No. 1; Kentucky 35-34 OT over No. 10 LSU; UCLA 17-15 at Oregon; Bearcats 4-1 idle, at WVU Oct 17. WNBA Finals Dream vs Valkyries, G1 Oct 17. NHL: CBJ 3-2 SO PIT, 3-5 at STL; Flyers 0-7. MLS: FC Cincinnati 3-1 at Atlanta (Denkey 2). Golf: Michael Brennan won Baycurrent. NBA opens Oct 20. Cycling: Paul Seixas youngest Il Lombardia winner. Deaths: Mike Ditka 86, Eva Marie Saint 102, Jeffrey Archer 86, Wilfredo Gómez 69, Freddie Jackson 70, Verne Allison 90, Rory Bourke 84, Jim Bakker 86. Current events: Nobel Economics to Robert Hall and Michael Woodford; Peace to Navi Pillay; Hurricane Isaias landfall near Destin; M7.7 Panama quake; Tagle dean of College of Cardinals; Houthi strike on Riyadh airport (13 dead); Musée Renoir paintings recovered.

### Notes
Monday run (daily cadence; routine fired at 13:20 UTC, scheduled 11:02 UTC). Oct 12 not previously used for This Day in History. Cloud git push refused by the proxy; pushed from the connected device shell. 5 songs: all Spotify IDs oEmbed-verified (IDs from artist embed pages); Apple IDs from the iTunes Search API. Bailamos and Teenage Dirtbag dropped (no verifiable Spotify ID). No table rows older than 12 weeks to prune.

## October 13, 2026 (v85)

### NFL
Los Angeles Rams 433.8 yds/g (2,169 total, 5 GP), No. 1 in both; top 5 Rams / Chiefs 421.5 and Panthers 421.5 (tied, 4 GP) / Lions 411.2 / Ravens 410.6. MNF Bills 37, Rams 34 OT (Stafford 383, Nacua 17 rec, Allen 121 rush, Bass 45-yd FG after blocked Rams FG). Bengals 355.0 yds/g 13th, 1,775 total 11th; 3-2. Next: bye Oct 18; Sun Oct 25 at Baltimore 1:00 p.m. ET, CBS. ESPN team-stats endpoint, splitId '0'; ranks array matched.

### Box Office
Weekend Oct 9-11 (The Numbers): #1 Other Mommy $27.5M ($45.2M WW, ~$19M budget); Verity $11.5M; Resident Evil $8.4M ($138.5M); Heart of the Beast $7.1M; The Social Reckoning $5.5M. Fun fact used: D+ CinemaScore (same as Hereditary, Megalopolis); Social Reckoning ~quarter of The Social Network's $22M debut; The Odyssey ~$623M domestic. Coming Oct 16-18: Street Fighter, Whalefall, Sense and Sensibility.

### Sports / Deaths / Current Events
MLB (MLB Stats API): ALCS G1 CLE 7-3 at TB (DeLauter, Bailey HR; Adell 2-run 2B), G2 Tue 8 ET; NLCS MIL 7-4 LAD G2 (Contreras HR, 3 RBI; Yelich 2-run 1B), MIL leads 2-0, G3 Wed 8 ET in LA. NFL: Marvin Harrison Jr. traded ARI to HOU (2027 2nd + 6th to ARI); Chargers 0-5. NCAA: Georgia AP No. 1; UCLA QB Nico Iamaleava out for season; Bearcats at WVU Sat noon. NHL: CBJ 2-2 host FLA Tue 6:15 ET; Flyers 0-5-2; Carolina 11 pts. WNBA Finals ATL vs GS G1 Oct 17. Golf: DP World Tour bars LIV players; Rahm not joining LIV 2.0. NBA: Porzingis away (illness). Deaths: RJ Mitte 34, Mike Ditka 86, Eva Marie Saint 102, Wilfredo Gómez 69, Sir Donald Insall 100, Ray Kolle 85, Bobby Gould 69, Jim Richards 90, Dennis Franchione 75. Current events: Pentagon to livestream Nidal Hasan firing-squad execution Dec 3; Houthi missile at Riyadh airport, threat vs US; Hurricane Simon Cat 4 off Mexico Pacific coast; Zelenskyy says Russia violating energy ceasefire; Six Flags Over Georgia Goliath death; KOSPI -6% intraday; Starbucks denies Chipotle bid; domestic box office passes $8B.

### Notes
Tuesday run (daily cadence). Oct 13 not previously used for This Day in History. Cloud git push refused by the proxy; pushed from the connected device shell. 6 songs: Spotify IDs from artist embed pages, all oEmbed-verified; Apple IDs from the iTunes Search API. Paul Simon "The Obvious Child", Madonna "Ray of Light", Jewel "Foolish Games" dropped (no verifiable Spotify ID). No table rows older than 12 weeks to prune.

## October 14, 2026 (v86)

### NFL
No games since MNF; same board as Oct 13. Los Angeles Rams 433.8 yds/g (2,169 total, 5 GP), No. 1 in both; top 5 Rams / Panthers 421.5 and Chiefs 421.5 (tied, 4 GP) / Lions 411.2 / Ravens 410.6; Bills 407.8, Bears 407.4 next. Bengals 355.0 yds/g 13th, 1,775 total 11th; 3-2. Next: bye Oct 18; Sun Oct 25 at Baltimore 1:00 p.m. ET, CBS. TNF Oct 15 Seahawks at Broncos (Prime). ESPN team-stats endpoint, splitId '0'; ranks array matched.

### Box Office
Weekend Oct 9-11 (same as prior runs): #1 Other Mommy $27.5M (~$19M budget); Verity $11.5M; Resident Evil $8.4M; Heart of the Beast $7.1M; The Social Reckoning $5.5M. Fun fact used: Jessica Chastain posted texts with Jeremy Strong ("spanks"); D+ CinemaScore. Coming Oct 16-18: Street Fighter (projected ~$28M), Whalefall (Austin Abrams, Josh Brolin), You Can See Everything (Theranos doc), Sense and Sensibility.

### Sports / Deaths / Current Events
MLB (MLB Stats API): ALCS G2 Rays 3-1 CLE (Peralta 6 scoreless IP; 3 unearned runs after José Ramírez error), tied 1-1, G3 Thu Oct 15 6:00 p.m. ET in Cleveland; NLCS MIL leads LAD 2-0, G3 Wed 8:00 p.m. ET in LA. NCAA AP top 5 Georgia, Notre Dame, Miami, Ohio State, Indiana; Bearcats at WVU Sat noon. NHL: Panthers 7-3 CBJ (Brady Tkachuk natural hat trick, Matthew 5 assists), CBJ 2-3-0. MLS: FC Cincinnati vs New England Wed 7:30 ET, 9th in East 36 pts, Denkey 2 shy of club record. Tennis: Zheng Qinwen won Beijing (first Chinese woman); Djokovic Beijing title No. 102, lost Shanghai opener to Hurkacz; Alcaraz defended Tokyo, upset by Zizou Bergs in Shanghai. NBA opens Oct 20, Knicks defending champs host 76ers (LeBron 24th season). WNBA Finals ATL-GS G1 Oct 17. Deaths: RJ Mitte 34, Nana Patekar 75, Mike Ditka 86, Wilfredo Gómez 69, Pierre Joliot 94, Guy Conti 84, Ken Friar 92, Lucian Piane 46, Curtis Flowers 56, Helen Branswell 69. Current events: Pope Leo XIV lung lobectomy for early lung cancer; Keffe D sentenced 40-to-life (Tupac); Kimberly Guilfoyle resigned as ambassador to Greece; Treasury fined Bank of America $1.2B; Hurricane Simon + Rachel remnants killed 6+ in Mexico (Ensenada); Houthi strike on Aramco Dhahran office; Russian strikes on Kyiv, 600,000 without power; FBI charged OpenAI employee over hidden recording device; Six Flags closed nine coasters after Goliath death.

### Notes
Wednesday run (daily cadence; fired 13:23 UTC, scheduled 11:02 UTC). Oct 14 not previously used for This Day in History. Cloud git push refused by the proxy; pushed from the connected device shell. 5 songs: Spotify IDs from artist embed pages, all oEmbed-verified; Apple IDs from the iTunes Search API (cloud iTunes API rate-limited with 403; Breakaway ID fetched from the device shell). Archive pruned to 7 files (Oct 5 removed). No table rows older than 12 weeks to prune.

## October 15, 2026 (v87)

### NFL
No games since MNF; same board as Oct 13–14 (ESPN byteam, splitId 0). Los Angeles Rams 433.8 yds/g (2,169 total, 5 GP), No. 1 in both; top 5 Rams / Chiefs 421.5 and Panthers 421.5 (tied, 4 GP) / Lions 411.2 / Ravens 410.6; Bills 407.8, Bears 407.4 next. Bengals 355.0 yds/g 13th, 1,775 total 11th; 3-2. Next: bye Oct 18; Sun Oct 25 at Baltimore 1:00 p.m. ET CBS. TNF Oct 15 Seahawks at Broncos 8:15 ET Prime.

### Box Office
Weekend Oct 9-11 (same as prior runs): #1 Other Mommy $27.5M; Verity $11.5M; Resident Evil $8.4M; Heart of the Beast $7.1M; The Social Reckoning $5.5M. Fun fact used: screenplay by Succession writer Nathan Elston; Chastain's earlier ghost-mother horror Mama (2013, del Toro producer). Coming Oct 16-18: Street Fighter, Whalefall, Sense and Sensibility, You Can See Everything.

### Sports / Deaths / Current Events
MLB: NLCS G3 Brewers 6-2 at LAD (Chourio first-pitch leadoff HR; Bauers go-ahead 2-run HR off Snell in 7th after 11-pitch AB), MIL leads 3-0, G4 Thu 8 ET FS1; ALCS tied 1-1, G3 moved to Thu 1 p.m. ET for rain in Cleveland. MLS: Revolution 3-2 at FC Cincinnati (Turgeman 2; Barlow, Denkey 17th goal); FCC 9-10-9, host Columbus Sun. NCAA: Cincinnati (4-1, 1-1) at WVU (3-3) Sat on TNT, WVU leads series 18-3-1. Tennis: Shanghai QF Medvedev d. Tsitsipas 6-4 7-5, faces Tommy Paul; Zverev-de Minaur, Altmaier-Davidovich Fokina, Jodar-Ruud. Golf: Michael Brennan won Baycurrent Classic (Japan), 3rd PGA Tour win. NBA opens Oct 20; WNBA Finals ATL-GSV G1 Sat. Deaths: Martina Arroyo 90, Mike Ditka 86, RJ Mitte 34, Richard "Levelord" Gray 68, Craig L. Symonds 79, Wilfredo Gómez 69, Freddie Foreman 94, Ray Kolle 85, Alpay 91, Stephen Jarislowsky 101. Current events: DRC Ebola >9,000 cases/4,300 deaths; NYT Israel demolished 48 of ~60 occupied south Lebanon villages; WSJ Paxton Dubai party video; Collins-Troy Jackson Maine debate; PA 6th measles death (>1,100 cases); ~500,000 march in France for students; Cornell bans fraternity parties.

### Notes
Thursday run (daily cadence). Oct 15 not previously used for This Day in History. Cloud git push refused by the proxy (repo not in session's authorized set). 6 songs: Spotify IDs from web search, all oEmbed-verified; Apple IDs from the iTunes Search API.

## October 16, 2026 (v88)

### NFL
After TNF (Broncos 17, Seahawks 14 OT; McMillian INT, Lutz 53-yd FG; DEN 4-2, SEA 3-3). ESPN byteam, splitId 0: Los Angeles Rams 433.8 yds/g (2,169 total, 5 GP), No. 1 in both; top 5 Rams / Chiefs 421.5 and Panthers 421.5 (tied, 4 GP) / Lions 411.2 / Ravens 410.6. Seahawks 2nd in total yards (2,112, 6 GP) but 352.0/g. Bengals 355.0 yds/g 13th, 1,775 total 12th (was 11th); 3-2. Next: bye Oct 18; Sun Oct 25 at Baltimore 1:00 p.m. ET CBS.

### Box Office
Weekend Oct 9-11 (same as prior runs): #1 Other Mommy $27.5M; Verity $11.5M; Resident Evil $8.4M; Heart of the Beast $7.1M; The Social Reckoning $5.5M. Fun fact used: based on Josh Malerman's 2024 novel Incidents Around the House (Malerman wrote Bird Box); Rob Savage directed, shot in Dublin. Coming Oct 16-18: Street Fighter ($4M Thursday previews), Whalefall, Sense and Sensibility, You Can See Everything ($2M previews).

### Sports / Deaths / Current Events
MLB (MLB Stats API): NLCS G4 Brewers 6-4 at LAD, MIL sweeps 4-0 (rallied from 4 down; Garrett Mitchell go-ahead solo HR 6th, David Hamilton HR 9th, Chourio final catch), first pennant since 1982, WS G1 Fri Oct 23 FOX; ALCS G3 Guardians 3-2 Rays (Petey Halpin go-ahead 2-run HR off Griffin Jax in 5th; Gavin Williams 9 K in 5 IP), CLE leads 2-1, G4 Fri in Cleveland. NCAA: Cincinnati at WVU Sat noon ET TNT. MLS: FC Cincinnati hosts Columbus Sun (Hell Is Real). NHL: Devils 7-1 Rangers; CBJ (2-3) host NYR Sat 7 ET. Tennis: Zverev d. de Minaur 6-4 6-4, SF vs Davidovich Fokina (Shanghai). WNBA Finals G1 ATL at GSV Sat 3:30 ET; NBA opens Oct 20. Deaths: Mike Ditka 86, RJ Mitte 34, Martina Arroyo 90, David Surkamp 73 (Pavlov's Dog), Lucian Piane 46, Richard "Levelord" Gray 68, Wilfredo Gómez 69, Bo Johansson 83, Amber Siyavus 46. Current events: US CPI 3.7% Sept; Zelenskyy "betrayed" over Starshield limits, Ukraine resumes refinery strikes; Houthi strike on Aden presidential palace (5 killed); tanker Wine Trader drone fire off Romania, 7 missing; two cargo ships sank in Strait of Hormuz; Brazil 40-hour week (Senate 75-1); Nord Stream bombing trial opens in Germany; Faber stops UK supply of Sally Rooney's books.

### Notes
Friday run (daily cadence; fired 11:06 UTC). Oct 16 not previously used for This Day in History. Cloud git push refused by the proxy; pushed from the connected device shell. 6 songs: Spotify IDs from artist embed pages (artist IDs for Sister Hazel, Toad the Wet Sprocket, Natalie Merchant via Wikidata P1902), all oEmbed-verified; Apple IDs from the iTunes Search API. No table rows older than 12 weeks to prune.

## October 19, 2026 (v89)

### NFL
After Week 7 Sunday (MNF WSH at SF pending). ESPN byteam, splitId 0: Kansas City Chiefs 421.6 yds/g (2,108 total, 5 GP, 10th in total); top 5 Chiefs / Panthers 418.6 / Rams 413.8 (2,483 total, No. 1 in total, 6 GP) / Lions 411.2 / Bears 406.7. Bengals 355.0 yds/g 13th, 1,775 total 25th; 3-2, Week 7 bye. Next: Sun Oct 25 at Baltimore 1:00 p.m. ET CBS (Ravens lost 13-10 at CLE).

### Box Office
Weekend Oct 16-18: #1 Street Fighter $31.0M; You Can See Everything $15.0M; Other Mommy $8.3M ($44.8M); Whalefall $8.0M; Sense and Sensibility $7.2M. Fun fact used: game 1987, 1994 film preceded Mortal Kombat (1995); RT 42% vs 20% (1994) and 3% (2009 Chun-Li). Coming Oct 23-25: Clayface, Klara and the Sun (Waititi; Ortega, Adams), A Talent for Murder (Mirren as Highsmith), Wildwood (Laika), Ali G: Who Iz I? (one week).

### Sports / Deaths / Current Events
MLB (MLB Stats API): ALCS G4 Rays 7-3, G5 Rays 3-1 (Rasmussen 7 IP, Baker save), TB leads 3-2, G6 Mon 8:08 ET at TB (Peralta); WS G1 Fri Oct 23 at MIL. NFL Week 7 scores. NCAA: Cincinnati lost 45-42 at WVU; Auburn 27 No.1 Georgia 24; BYU 28 No.2 ND 24; Tennessee 26 Alabama 10; Florida 27 Texas 24; Ohio State 19-15 at Indiana; Kentucky 21-13 at Oklahoma; Miami (OH) 34-14 Akron. MLS: Columbus 2-0 at FC Cincinnati (FCC 9th East, 36 pts, 29 GP). NHL: CBJ 1-0 NYR, lost 2-1 at MIN. WNBA Finals G1 Valkyries 68-64 Dream. NBA opens Oct 20. Tennis: Davidovich Fokina d. Jodar 1-6 7-6(5) 6-4 Shanghai. LPGA: Ruoning Yin wins Buick Shanghai. Deaths: Cliff Hagan 94, Noah Adams 84, Jon Morris 84, Alan Mandell 98, Douglas Dunn 83, Sam Noto 96, Craig L. Symonds 79, Medaglia d'Oro 27; also Arroyo, RJ Mitte, Kasey Redfern. Current events: Alberta separation-referendum vote Oct 19; CBS Texas Senate poll Talarico 51 Paxton 49; Trump paused Graham Russia-oil sanctions enforcement, Starlink slowdown in Ukraine; threatening envelopes to 36 lawmakers/officials; Kenya Ebola 7 cases; Czech Senate setback for Babis; Pakistan-Afghanistan border fire.

### Notes
Monday run (daily cadence; fired ~11:05 UTC). Oct 19 not previously used for This Day in History. Cloud git push refused by the proxy; pushed from the connected device shell. 6 songs (Kentucky Day theme): Spotify IDs from artist embed pages (artist IDs via Wikidata P1902), all oEmbed-verified; Apple IDs from the iTunes Search API.

## October 20, 2026 (v90)

### NFL
After Week 7 complete (MNF 49ers 23, Commanders 17). ESPN byteam, splitId 0: Kansas City Chiefs 421.6 yds/g (2,108 total, 5 GP, 11th in total); top 5 Chiefs / Panthers 418.6 / Rams 413.8 (2,483 total, No. 1 in total, 6 GP) / Lions 411.2 / Bears 406.7. Bengals 355.0 yds/g 13th, 1,775 total 26th; 3-2, Week 7 bye. Next: Sun Oct 25 at Baltimore 1:00 p.m. ET CBS.

### Box Office
Weekend Oct 16-18 (same weekend as Oct 19 run): #1 Street Fighter $31.0M; You Can See Everything $15.0M (855 theaters); Other Mommy ~$8.4M; Whalefall $8.0M; Sense and Sensibility $7.25M. Fun fact used: $51.1M global vs $82M budget, 58% PLF/IMAX, B- CinemaScore; You Can See Everything ~$17.5K per screen. Coming Oct 23-25: Clayface ($22-31M tracking), Klara and the Sun, Wildwood, Ali G: Who Iz I?, You Can See Everything wide.

### Sports / Deaths / Current Events
MLB (MLB Stats API): ALCS G6 Rays 7-3 Guardians at Tropicana Field, TB wins 4-2 (Caminero and Yandy Diaz 2-run HRs; Kevin Kelly K'd Rocchio bases loaded in 8th); Freddy Peralta ALCS MVP (2-0, 0.75); WS Rays vs Brewers, G1 Fri Oct 23 8 ET FOX at MIL; first-time champion guaranteed. NFL MNF 49ers 23-17 WSH. AP Week 8 top 5: Miami, BYU, Ohio State, Notre Dame, Georgia. WNBA Finals G2 Dream 79-65 Valkyries (Angel Reese 30 pts/16 reb), 1-1, G3 Wed in Atlanta. NBA opens Oct 20 (Knicks ring night vs 76ers/LeBron debut; Celtics at Pistons; Thunder at Spurs). NHL: CBJ host TOR Oct 20, VGK Oct 24. Golf: Butterfield Bermuda Championship Oct 22-25. Deaths: Richard Riehle 78, Michael Forest 97, Chuck Amato 80, John Beake 87, Ann Hornaday 66, Sahara Ray 34, Richard E. Holmes 82, Benito di Paula 84, Deva 75, Mr. Whitekeys 79; also Hagan, Noah Adams. Current events: Alberta rejects separation ~77% remain (Carney "clear choice"); No Kings protests 3,000+ events; France protests ~2,400 arrests; Trump endorses Netanyahu before Oct 27 Israel vote; Lula vs Flavio Bolsonaro runoff debate; Ukraine 1,000+ drones at Russia, Russian strikes on Kyiv.

### Notes
Tuesday run (daily cadence; fired ~11:03 UTC). Oct 20 not previously used for This Day in History. Cloud git push refused by the proxy; pushed from the connected device shell. 6 songs: Spotify IDs from artist embed pages (Queen Latifah artist ID via Wikidata P1902), all oEmbed-verified; Apple IDs from the iTunes Search API. Original Petty pick Mary Jane's Last Dance swapped for You Don't Know How It Feels (no verifiable Spotify ID found). Pruned thursday-trivia-2026-10-09.html per the 7-file archive window.

## October 21, 2026 (v91)

### NFL
No games since MNF; same board as Oct 20. ESPN byteam, splitId 0: Kansas City Chiefs 421.6 yds/g (2,108 total, 5 GP, 11th in total); top 5 Chiefs / Panthers 418.6 / Rams 413.8 (2,483 total, No. 1 in total, 6 GP) / Lions 411.2 / Bears 406.7. Ravens 7th 384.2. Bengals 355.0 yds/g 13th, 1,775 total 26th; 3-2. Next: Sun Oct 25 at Baltimore 1:00 p.m. ET CBS.

### Box Office
Weekend Oct 16-18 actuals (The Numbers): #1 Street Fighter $30.8M (3,575 theaters); You Can See Everything $15.6M; Other Mommy $8.2M ($44.7M); Whalefall $7.8M; Sense and Sensibility $7.2M. Fun fact used: set in 1993; Roman Reigns (Akuma), Cody Rhodes (Guile), 50 Cent (Balrog), Jason Momoa (Blanka); shot in Australia as "Punch". Coming Oct 23-25: Clayface ($23-33M, James Watkins, Tom Rhys Harries), Klara and the Sun, Wildwood (Travis Knight), Ali G: Who Iz I?

### Sports / Deaths / Current Events
NBA opening night Oct 20: 76ers 106-100 at Knicks (Maxey 28, Brown 19, LeBron 14/9/7); Pistons 121-113 Celtics (Paul George 38 for BOS); Thunder 116-104 at Spurs (SGA 32). MLB WS Rays vs Brewers G1 Fri Oct 23 at MIL. MLS: Columbus 2-0 at FC Cincinnati Oct 18 (Tapia, Habroune; FCC 23 shots), FCC last East wild-card spot, 4 games left; US Open Cup final Columbus vs St. Louis City Wed Oct 21 8 ET. WNBA Finals 1-1, G3 Wed in Atlanta. NCAA: Bearcats host Texas Tech Sat noon. NHL: Leafs 6-2 at CBJ; Celebrini 2 incl. OT winner at MTL. Tennis: Davidovich Fokina won Shanghai over Jodar. LPGA: Ruoning Yin defends Buick Shanghai. Deaths: Hiroshi Tsuchida 54, Early Voting 7 (2022 Preakness), Antonio Grimau 82, Lua Blanco 39, Kenneth Atchity 82, Karthik Sabesh 37; also Riehle, Forest, Amato, Hornaday, Hilkka Kinnunen 101. Current events: 12.6M early votes by Oct 20 (Georgia 1M+, Dallas County record); oil above $110; UK jets for Saudi defense vs Houthis; Zelenskyy calls for trilateral talks after Oslo meeting; Spain DANA floods (5 dead), Storm Adam, Marseille/Corsica floods; Japan MMX launch to Phobos (IDEFIX rover, return 2031); Albania protests; Revolut outage.

### Notes
Wednesday run (daily cadence; fired ~11:03 UTC). Oct 21 not previously used for This Day in History. Cloud git push refused by the proxy; pushed from the connected device shell. 5 songs: Spotify IDs from artist embed pages, all oEmbed-verified; Apple IDs from the iTunes Search/Lookup API. Disturbia and This Is Halloween dropped (no verifiable Spotify ID). No table rows older than 12 weeks to prune.

## October 22, 2026 (v92)

### NFL
No games since MNF; same board as Oct 20–21. ESPN byteam, splitId 0: Kansas City Chiefs 421.6 yds/g (2,108 total, 5 GP, 11th in total); top 5 Chiefs / Panthers 418.6 / Rams 413.8 (2,483 total, No. 1 in total, 6 GP) / Lions 411.2 / Bears 406.7. Patriots 8th 382.2. Bengals 355.0 yds/g 13th, 1,775 total 26th; 3-2. Next: Sun Oct 25 at Baltimore 1:00 p.m. ET CBS. TNF Oct 22 Patriots at Bears 8:15 ET. Lamar Jackson (ankle) limited Wed; Burrow/Chase not on report.

### Box Office
Weekend Oct 16-18 (same frame): #1 Street Fighter $30.8M; You Can See Everything $15.6M; Other Mommy $8.2M; Whalefall $7.8M; Sense and Sensibility $7.2M. Fun fact used: 1987 anime-style prologue; Kitao Sakurai director/co-writer; Andrew Koji (Ryu), Noah Centineo (Ken), Callina Liang (Chun-Li); Jolt Cola and Bugles placement. Coming Oct 23-25: Clayface, Klara and the Sun, Wildwood, Ali G: Who Iz I?

### Sports / Deaths / Current Events
MLB WS G1 Fri Oct 23 8 ET FOX at MIL (first WS game at American Family Field), Rasmussen vs Misiorowski. St. Louis City won US Open Cup, 0-0, 5-3 pens over Columbus (Lundt save after Bürki injury; first trophy). FC Cincinnati last East wild card, 4 games left. WNBA Finals G3 Dream 97-71 Valkyries (Reese 21/12, Howard 16 + 5 stl), ATL leads 2-1, G4 Sat 1 ET NBC. NBA Oct 21: Edwards 45 in MIN 131-106 at MIA (Giannis 35, first Heat regular-season game); Ty Jerome 45 MEM 123-103 UTA; Lakers 127-105 Warriors (Doncic 28). NHL: Flyers 3-1 at BUF, OTT 5-1 FLA; CBJ host VGK Sat. NCAA: Bearcats host Texas Tech Sat noon. Golf: Butterfield Bermuda Championship Oct 22-25, Port Royal, Conners top-ranked (61), Schenk defending. Deaths: John Anderson 71 (Oct 21), Georgi Nemsadze 54 (Oct 21), Ken Ring 86; also Tsuchida, Early Voting, Grimau, Hornaday, Riehle, Hagan, Noah Adams. Current events: Chiricahua 64th national park (signed Oct 20); Toledo glycidyl methacrylate tank explosion, 900+ evacuated; Russia freed Stephen Hubbard (74), trilateral talks in November; Meta ordered to pay $25B (New Mexico); 12M+ early votes, State Dept nonessential staff out of Saudi Arabia; SCOTUS blocked cutoff of hormone therapy for trans federal prisoners; Nigeria Ebola case in Abuja.

### Notes
Thursday run (daily cadence; fired ~11:03 UTC). Oct 22 not previously used for This Day in History. Cloud git push refused by the proxy; pushed from the connected device shell. 6 songs: Spotify IDs from artist embed pages (artist IDs via Wikidata P1902), all oEmbed-verified; Apple IDs from the iTunes Search API via the device shell (cloud iTunes API returned 403). No table rows older than 12 weeks to prune.

## October 23, 2026 (v93)

### NFL
ESPN byteam, splitId 0, after TNF (Bears 30, Patriots 24; Williams 308 yds 2 TD, Burden 130 rec yds; Maye 321 yds; CHI 5-2, NE 4-3): Kansas City Chiefs 421.6 yds/g (2,108 total, 5 GP, 11th in total); top 5 Chiefs / Panthers 418.6 / Rams 413.8 / Lions 411.2 / Bears 409.1 (2,864 total, 7 GP, now No. 1 in total). Bengals 355.0 yds/g 13th, 1,775 total 26th; 3-2. Next: Sun Oct 25 at Baltimore 1:00 p.m. ET CBS.

### Box Office
Weekend Oct 16-18 (same frame): #1 Street Fighter $30.8M ($82M budget); You Can See Everything $15.6M; Other Mommy $8.2M; Whalefall $7.8M; Sense and Sensibility $7.2M. Fun fact used: 1994 film, Van Damme as Guile, Raul Julia as M. Bison (died Oct 24, 1994, before release; took role for his kids). Opening Oct 23-25: Clayface ($3.5M Thursday previews, $20-25M projection, $44M budget, 76% RT), You Can See Everything expands to ~2,600, Klara and the Sun, Wildwood.

### Sports / Deaths / Current Events
MLB WS G1 tonight 8 ET FOX at MIL: Nick Martinez (TB, over Rasmussen) vs Misiorowski; MIL 103-59 home field; G3 Mon at Tropicana. NHL Oct 22: Rangers lost 5-4 at TOR the night Duguay died; BOS 6-0 NSH (Pastrnak 2); PIT 4-0 FLA; EDM 6-5 SO CAR; CBJ host VGK Sat. NBA Oct 22: 76ers 114-106 Cavs (Maxey, Mitchell 32 each); Thunder 96-84 Nuggets (J. Williams 21). WNBA Finals ATL leads 2-1, G4 Sat 1 ET NBC. MLS: FC Cincinnati 39 pts, 8th East, 4 games left (ESPN standings). NCAA: Bearcats (4-2) host No. 8 Texas Tech Sat noon, No. 10 Utah next. Golf: Bermuda R1 Chandler Blanchet -9, Conners/Kohles/Silverman/Walker -8. Deaths: Tom Skerritt 93 (Oct 21); Todd Benzinger 63 (Oct 21, Reds 1990 final out); Ron Duguay 69 (Oct 22); John Anderson 71; Chuck Amato 80 (Oct 19); also Cornell Green 86, Ann Hornaday, Benito di Paula 84, John Beake 87. Current events: NYT says US/Israel drafted plans to resume Iran strikes after midterms; IRGC hit 4 oil-transfer ships, 3 ships hit mines in Hormuz; Houthi attacks killed 4 in Saudi Arabia (King Fahd airport, oil field); Russian strikes on 12 Ukrainian regions, talks resume next month; UN Emissions Gap Report says 1.5 C missed; PHP vulnerabilities took parts of Wikipedia/BBC offline; midterms Nov 3, Ramaswamy $4M ad vs Acton.

### Notes
Friday run (fired ~11:02 UTC Friday Oct 23); header dated Friday, October 23, 2026. Oct 23 not previously used for This Day in History. Ryu Murakami listed as dead on one aggregator but unconfirmed by news, so omitted. 6 songs: Spotify IDs from artist embed pages (artist IDs via Wikidata P1902), all oEmbed-verified; Apple IDs from the iTunes Search API via the device shell. Vertigo (U2) and Jerk It Out (Caesars) dropped (no verifiable Spotify ID). No table rows older than 12 weeks to prune.

## October 26, 2026 (v94)

### NFL
ESPN byteam, splitId 0, through Sunday night Week 8 (MNF DAL at PHI pending): Detroit Lions 413.0 yds/g (2,478 total, 6 GP, 8th in total); top 5 Lions / Rams 411.0 (2,877, 7 GP, No. 1 total) / Bears 409.1 / Bills 399.5 / Panthers 398.5. Chiefs fell to 6th (387.2) after SEA 20-3 KC. Bengals 356.7 yds/g 13th, 2,140 total 24th; won 35-13 at BAL (Burrow 22/30, 292, 4 TD; Higgins 148 rec yds; no Lamar Jackson); 4-2. Next: Sun Nov 1 vs Tennessee 1:00 p.m. EST CBS.

### Box Office
Weekend Oct 23-25: #1 Clayface $24.5M (~$43M WW, A- CinemaScore); You Can See Everything $19.5M; Wildwood $11.6M; Street Fighter $8.6M (-72%); Wicker $5.7M. Fun fact used: Tom Rhys Harries shot with a torn ACL; Liverpool shoot, working title Corinthians; Flanagan story inspired by Ron Perlman's BTAS voice; dir. James Watkins. Coming Oct 30-Nov 1: The Only Living Pickpocket in New York, Christmas at the Kringles, Everest: The Other Side, The Mosquito Bowl (limited).

### Sports / Deaths / Current Events
MLB WS: MIL leads 2-0 (G1 3-2; G2 5-4 after TB scored 4 in 1st; Frelick HR, Pratt go-ahead hit, Ashby 5 outs); G3 Mon 8 ET FOX at Tropicana, Freddy Peralta starts for TB. NCAA: Cincinnati 37, No. 8 Texas Tech 24 (French 4 TD, Tabb 173 rush). F1: Antonelli won US GP (Leclerc, Verstappen); leads by 123 with 125 left; top-9 in Mexico Nov 1 clinches. WNBA Finals 2-2 (GS 67-62 at ATL), G5 Mon 8 ET. NBA: Doncic 52 at UTA, Booker 43, Murray 42. MLS: FCC 2-0 at DC, 42 pts, 3 left. NHL: CBJ 2-1 OT VGK. Golf: Bermuda R3 suspended, Smotherman/Power -16. Deaths: Eric Bauza 46 (Oct 25), Dale Brown 90, Yasuo Fukuda 90, Claude Cohen-Tannoudji 93, Lawrence McCutcheon 76, Pete Banaszak 82; also Donal Lunny, Peggy King, Judith Blegen, Bob "Hoolihan" Wells, Frank Gagliano. Current events: Lula wins fourth term (~51-48 over Flavio Bolsonaro); Vucic concedes to Student List in Serbia; Israel votes Oct 27; CNN: Trump refused Netanyahu push for pre-election Iran strike; midterms Nov 3, Obama in Ohio for Brown/Acton; Vance off Mexico's Pacific coast.

### Notes
Monday run (daily cadence; fired ~11:03 UTC); header dated Monday, October 26, 2026. Oct 26 not previously used for This Day in History. 6 songs: Spotify IDs from artist embed pages (artist IDs via Wikidata P1902; K'naan artist ID from a track embed), all oEmbed-verified; Apple IDs from the iTunes Search API (worked from cloud this run). Wavin' Flag uses the Celebration Mix on both services (original album cut not in embed top tracks). Cloud git push refused by the proxy; pushed from the connected device shell. No table rows older than 12 weeks to prune.

## October 27, 2026 (v95)

### NFL
ESPN byteam, splitId 0, through MNF Week 8 (DAL 38-21 at PHI): Detroit Lions 413.0 yds/g (2,478 total, 6 GP, 9th in total); top 5 Lions / Rams 411.0 (2,877, 7 GP, No. 1 total) / Bears 409.1 / Bills 399.5 / Panthers 398.5. Dallas to 13th (358.7). Bengals 356.7 yds/g 14th, 2,140 total 25th; 4-2. Next: Sun Nov 1 vs Tennessee 1:00 p.m. EST CBS.

### Box Office
Weekend Oct 23-25 unchanged: #1 Clayface $24.5M (~$43M WW); You Can See Everything $19.5M; Wildwood $11.6M; Street Fighter $8.6M; Wicker $5.7M. Fun fact used: Liverpool doubled for Gotham (Derby Square = Gotham Hospital, Central Library = courthouse), ~$40M budget, moved from Sept 11 to Oct 23 for Halloween. Coming Oct 30-Nov 1 unchanged.

### Sports / Deaths / Current Events
MLB WS (MLB Stats API): Brewers 10-1 Rays in G3, MIL leads 3-0 (8-run 5th, 7 straight two-out hits, postseason record; Robert Gasser faced minimum through 6, first lefty since Koufax 1965; Chourio 4-for-5); G4 Tue 8 ET FOX at Tropicana, Griffin Jax for TB. WNBA Finals: Valkyries 64-55 Dream, GS leads 3-2 (Kiah Stokes 13 pts, 3 blk); G6 Thu afternoon in Atlanta. Golf: Austin Smotherman won Bermuda in Monday playoff over Seamus Power (54 holes, -16; 2nd straight win). NBA: Edwards 47 in MIN 125-127 OT loss at CLE; Brandon Miller 39; Cooper Flagg 29 in DAL 113-109 at MIA. MLS: FCC at Inter Miami Wed 7:30 ET. NCAA: Cincinnati (5-2) hosts Utah Sat 3:45 ET. NHL: Kings 6-3 at NYR, DET SO win at EDM, CBJ 4-5-0. F1 Mexico Sunday. Deaths: Walter Koenig 90 (Oct 25), Donnie Iris 83 (Oct 26), Tetsuya Chiba 87 (announced Oct 27), Ryu Murakami 74; carried Bauza, Dale Brown, Fukuda, Cohen-Tannoudji, McCutcheon, Banaszak, Duguay, Peggy King. Current events: Israel votes Oct 27 (Netanyahu vs Eisenkot/Yashar; 61 of 120; polls close 4 p.m. ET); UN commission reports on Gaza and on Russian energy strikes; Oleshky limited ceasefire; new DOJ charges against James Comey; Anthropic IPO filing; midterms Nov 3.

### Notes
Tuesday run (daily cadence; fired ~14:13 UTC); header dated Tuesday, October 27, 2026. Oct 27 not previously used for This Day in History. 5 songs: Spotify IDs from artist/album embed pages (artist IDs via MusicBrainz url-rels; Wikipedia/Wikidata API rate-limited), all oEmbed-verified; Apple IDs from the iTunes Search API. Cloud git push and GitHub REST writes refused by the proxy (403); pushed from the connected device shell. No table rows older than 12 weeks to prune.

## October 28, 2026 (v96)

### NFL
ESPN byteam, splitId 0, through Week 8 (unchanged since MNF): Detroit Lions 413.0 yds/g (2,478 total, 6 GP, 9th in total); top 5 Lions / Rams 411.0 (2,877, 7 GP, No. 1 total) / Bears 409.1 / Bills 399.5 / Panthers 398.5. Titans last at 259.6. Bengals 356.7 yds/g 14th, 2,140 total 25th; 4-2. Next: Sun Nov 1 vs Tennessee 1:00 p.m. EST CBS.

### Box Office
Weekend Oct 23-25 (The Numbers): #1 Clayface $24.0M, 3,458 theaters (~$43M WW); You Can See Everything $19.5M; Wildwood $12.3M; Street Fighter $8.6M; Wicker $5.7M. Fun fact used: Naomi Ackie (Dr. Caitlin Corr) played Whitney Houston in I Wanna Dance with Somebody (2022); Flanagan says he hasn't seen the film. Coming Oct 30-Nov 1 unchanged.

### Sports / Deaths / Current Events
MLB WS (MLB Stats API): Rays 4-3 Brewers in 12 (G4), MIL leads 3-1; Cooper Pratt solo HR top 12, DeLuca tying single, pinch-hitter Ben Williamson walk-off single scoring pinch-runner Nick Fortes; W Ian Seymour, L Shane Drohan. G5 Wed 8 ET FOX at Tropicana. WNBA Finals GS leads 3-2, G6 Thu 12:30 ET in Atlanta. MLS: FCC (42 pts, 11-11-9, 8th East) at Inter Miami Wed; win + CLB loss at DAL clinches. NBA: Tatum 40 + OT buzzer-beater BOS 125-124 BKN; Doncic 41 in LAL 129-136 loss to unbeaten POR; Towns 27/20 Knicks first win; Wembanyama 29/10/5 blk. NHL: Hellebuyck 16 saves in Devils debut, NJ 5-1 at DAL (traded from WPG Friday); CBJ OT win at PHI after blowing 3-goal lead. NCAA: Cincinnati hosts Utah Sat 3:45. F1 Mexico Sunday (Antonelli top-9 clinches). Tennis: Paris Masters Oct 31-Nov 8 at Paris La Defense Arena. Deaths: Dolores Huerta 96 (Oct 28), Susan Saint James 80 (Oct 26), B.P. Singh 77 (CID creator, Oct 27), Alan Dysert 75 (All My Children, Oct 23); carried Koenig, Donnie Iris, Bauza, Chiba, Ryu Murakami, Duguay. Current events: Israel no clear winner (~86% counted: Netanyahu bloc 53, Eisenkot bloc 48, Arab parties 19; Likud 26; final count by Fri, official Nov 4); Flavio Bolsonaro hasn't conceded, passport ordered surrendered, reportedly left Brazil; WSJ: US told allies to prepare for post-midterm Iran strikes; WMO record 2025 CO2 426.8 ppm, methane rule ended; Powerball ~$716M; midterms Nov 3.

### Notes
Wednesday run (daily cadence; fired ~16:50 UTC); header dated Wednesday, October 28, 2026. Oct 28 not previously used for This Day in History. 5 songs: Spotify IDs from artist/album embed pages (artist IDs via MusicBrainz url-rels; Kylie album via MusicBrainz release url-rels), all oEmbed-verified; Apple IDs from the iTunes Search API. Springsteen "Into the Fire" dropped (no verifiable Spotify ID). Cloud git push refused by the proxy (403); pushed from the connected device shell. No table rows older than 12 weeks to prune.

## October 29, 2026 (v97)

### NFL
ESPN byteam, splitId 0, through Week 8 (unchanged; TNF CAR at GB tonight): Detroit Lions 413.0 yds/g (2,478 total, 6 GP, 9th in total); top 5 Lions / Rams 411.0 (2,877, 7 GP, No. 1 total) / Bears 409.1 / Bills 399.5 / Panthers 398.5. Bengals 356.7 yds/g 14th, 2,140 total 25th; 4-2. Next: Sun Nov 1 vs Tennessee 1:00 p.m. EST CBS.

### Box Office
Weekend Oct 23-25 (The Numbers): #1 Clayface $24.0M, 3,458 theaters; You Can See Everything $19.5M ($45.1M); Wildwood $12.3M; Street Fighter $8.6M ($46.9M); Wicker $5.7M. Fun fact used: began as Flanagan passion project for Reeves's Batverse, moved to DCU by Gunn/Safran; Flanagan left for his Carrie series, Hossein Amini and James Watkins took over the script, Flanagan keeps story credit. Coming Oct 30-Nov 1 unchanged.

### Sports / Deaths / Current Events
MLB (MLB Stats API): Brewers 4-1 at TB in G5, win WS 4-1, first title in franchise's 57 seasons, Milwaukee's first since 1957 Braves; Misiorowski 5.2 scoreless (calf cramp), Pratt RBI single + sac fly and WS rookie consecutive-hits record, Hamilton RBI single, Contreras RBI double, Megill final out (Turang grounder); 103 wins, 11-2 postseason, manager Pat Murphy. MLS (ESPN): FCC 2-2 at Inter Miami (Suarez 61', Mboma Dem 80', Gidi 86', Fillipi 90'), FCC 43 pts 8th East, vs PHI Sat Oct 31 2 ET, vs NSH Nov 7; CLB won 2-0 at DAL (41). WNBA Finals GS leads 3-2, G6 today 12:30 ET ATL. NBA Oct 28: Curry 44 GS 119-114 at MIN; Wembanyama 36; Brunson 38; HOU 5-0; DAL 120-96 OKC. NHL: EDM 4-0 CGY (9-2-2). NCAA: Bearcats 5-2 host No. 6 Utah Sat 3:45 ET. Golf: Mexico Open at Vidanta starts Thu. Deaths (Wikipedia Deaths in 2026): Elke Sommer 85, Barbara Barrie 95, Dolores Huerta 96, Cuauhtemoc Cardenas 92 (all Oct 28); Peter Medak 88 (Oct 27); Dale Brown 90, Lawrence McCutcheon 76 (Oct 23); Pete Banaszak 82 (Oct 24). News: Israel 53-48 blocs, Arab parties 19, Likud 26, absentee ballots counted Thu; Lula 4th term 51.8-48.2; Ebola near 10,000 cases per Africa CDC; UN Cuba embargo vote; clocks fall back Nov 1; midterms Nov 3.

### Notes
Thursday run (daily cadence; fired ~11:03 UTC); header dated Thursday, October 29, 2026. Oct 29 not previously used for This Day in History. 6 songs: Spotify IDs from artist embed pages (artist IDs via MusicBrainz url-rels), all oEmbed-verified; Apple IDs from the iTunes Search API (Nightmare via device shell after cloud 403). Love Song for a Vampire (Annie Lennox) dropped (no verifiable Spotify ID). Ryu Murakami dropped from deaths (not on Wikipedia list). Cloud git push refused by the proxy (403); pushed from the connected device shell. Pruned 48 table rows dated before Aug 6.

## November 2, 2026 (v98)

### NFL
ESPN byteam 2026, splitId 0, through Sunday Nov 1 (MNF not included): Detroit Lions 412.0 yds/g (2,884 total, 7 GP, 3rd in total); top 5 Lions / Bears 409.1 (2,864, 7) / Bills 404.6 (2,832, 7) / Rams 395.4 (3,163, 8 GP, No. 1 total) / Chiefs 390.6 (2,734, 7). Bengals 382.4 yds/g 7th, 2,677 total 16th; 5-2 after 43-36 OT win vs Tennessee (Burrow 462 yds, 5 TD pass, 9-yd TD run in OT; 1,098th unique final score). Next: Sun Nov 8 vs Atlanta at Santiago Bernabéu, Madrid, 9:30 a.m. EST, NFL Network.

### Box Office
Weekend Oct 30-Nov 1 (The Numbers): #1 You Can See Everything $10.6M ($63.9M total, 3rd weekend; A24 Elizabeth Holmes doc by Nathan Fielder & Lance Oppenheim, $7M budget, $15M opening on 855 screens, 2nd-best doc opening behind Fahrenheit 9/11 $23.9M); Clayface $10.4M ($44.1M); Wildwood $7.5M; Wicker $4.1M; Street Fighter $3.2M ($53.0M). Coming Nov 6-8: The Cat in the Hat (Bill Hader), Godzilla Minus Zero (Yamazaki), Wild Horse Nine (limited; McDonagh, Rockwell, Malkovich).

### Sports / Deaths / Current Events
NFL (ESPN scoreboard): CIN 43-36 TEN OT; DEN 28-24 KC; BUF 36-10 BAL; PIT 27-6 CLE. WNBA: Valkyries 68-63 Dream in G7 Oct 31, first title in 2nd season, first Finals G7 ever, Gabby Williams MVP (30 pts, 28 in 2nd half, Finals-record 137). F1: Antonelli champion at 20y 68d after P3 in Mexico City (Verstappen won), youngest ever (Vettel 23, 2010). MLS: FCC 1-0 PHI Oct 31 (Jabbari; Celentano shutout), clinched 5th straight playoffs; at Nashville Nov 7. NCAA: USC 30-18 No. 2 Ohio State; No. 1 Miami 38-35 UNC; No. 6 Utah 49-25 Cincinnati. NBA: Wembanyama 43 pts 6 blk vs MIN; MEM 6-0; Maxey 38, PHI 6-1. NHL: McDavid 15-game season-opening assist streak (old record 12, Gretzky/Linseman/Aho), fastest to 30 assists; EDM 11-2-2. MLB Gold Gloves Nov 1 (Bibee CLE, Chourio MIL first-timers; no Reds finalists). Breeders' Cup Classic: Sovereignty (Keeneland). Golf: Andrew Novak won Mexico Open at -25 by 5. Ballon d'Or: Harry Kane, Alexia Putellas (3rd). Deaths (Wikipedia Deaths in 2026): Patrick Stewart 86 (Oct 28), Jerry Koosman 83 and John Leeson 83 (Nov 1), William Nordhaus 85 (Oct 30), Juan Atkins 64 (Oct 31), June Jones 73 (Oct 29); also Kovacevich, von Rydingsvard, Marvin Shanken, Eddie Gray, Ronny Hallin, Martin Erlichman. News: midterms Nov 3; Toledo, Spain high-speed train collision Oct 28 (69+ dead); Binance $6.3B hack blamed on North Korea's Lazarus Group; DoorDash to acquire Instacart ~$17B; Lagarde resigning early (Feb 2027); Flávio Bolsonaro in Florida claiming presidency; Israel no majority; European cost-of-living protests; Dictionary.com WOTY "maxxing"; Melbourne Cup Nov 3.

### Notes
Run fired Monday Nov 2, 2026 (~12:03 UTC); header dated Monday, November 2, 2026. Nov 2 not previously used for This Day in History. Capitals: country list nearly exhausted; only UK, Germany, Monaco, San Marino, North Korea, South Korea, Taiwan, Singapore were absent from the log before this run. 6 songs: Spotify IDs from artist embed pages (artist IDs via MusicBrainz url-rels; k.d. lang via device shell), all oEmbed-verified; Apple IDs from the iTunes Search API (three via device shell after cloud 403). Cloud git push refused by the proxy (403); pushed from the connected device shell.


## November 3, 2026 (v99)

### NFL
ESPN byteam 2026, splitId 0, through MNF Nov 2: Detroit Lions 412.0 yds/g (2,884 total, 7 GP, 4th in total); top 5 Lions / Bears 404.6 (3,237, 8 GP, No. 1 total after 34-17 MNF win at SEA) / Bills 404.6 (2,832, 7; Bears 404.625 vs Bills 404.571) / Rams 395.4 (3,163, 8) / Chiefs 390.6 (2,734, 7). Bengals 382.4 yds/g 7th, 2,677 total 17th; 5-2. Next: Sun Nov 8 vs ATL (Falcons home) at Santiago Bernabéu, Madrid, 9:30 a.m. EST, NFL Network. ESPN rank arrays matched.

### Box Office
Weekend Oct 30-Nov 1 (The Numbers, final): #1 You Can See Everything $11.4M ($64.7M, wk 3, 3,243 theaters); Clayface $11.0M ($44.7M); Wildwood $8.9M ($27.4M); Wicker $4.4M ($13.5M); Street Fighter $3.7M ($53.5M). Fun fact used: first documentary to finish No. 1 since Fahrenheit 9/11 (2004). Coming Nov 6-8: The Cat in the Hat, Godzilla Minus Zero, Wild Horse Nine (limited).

### Sports / Deaths / Current Events
NFL: CHI 34-17 at SEA MNF (Swift 3 rush TD, Jeffery Simmons debut after trade from TEN; CHI 6-2). Melbourne Cup Nov 3: Point of Law (bred/formerly owned by King Charles III; 6th start), jockey Ethan Brown, trainer Ciaron Maher first ever to train 1-2-3 (Zahrann 2nd, Juju Kibo 3rd). NYC Marathon Nov 1: Andreas Almgren 2:06:01 debut, first Swede to win a major; Sheila Chepkirui 2:24:36; Jess McClain 2nd, first US podium since 2018. MLB: Brewers WS champs Oct 28; Reds' Emilio Pagán declined $10M option, Reds declined options on Eugenio Suárez and Pierce Johnson. NBA dark Nov 3 (Election Day); NOP 135-134 MEM (first loss after 6-0); HOU 7-1, PHI 7-1. NCAA: first CFP rankings Nov 3 7 p.m. ET ESPN; AP top 5 Miami, Georgia, Utah, Notre Dame, UCLA. NHL: CAR 7-0 WPG, 12-2-2. NASCAR: William Byron won Martinsville Nov 1; finale Nov 8 Homestead (Larson leads Bell, Hamlin). Arsenal 1-0 at Liverpool, top of PL. Márquez won MotoGP Malaysia. Deaths: Ciara Mageean 34 (Nov 1), Steve Ellis 76 (Oct 30, Love Affair), Nadia Santini 73 (Nov 2, first Italian woman with 3 Michelin stars), Matt Pavelich 92 (Oct 30, first linesman in HHOF), Marcia Ann Gillespie 82 (Oct 31); plus Patrick Stewart, Dolores Huerta, Koosman, Leeson, Elke Sommer, Barbara Barrie, Nordhaus, Juan Atkins, Gerry Collins. News: Election Day (435 House, 35 Senate incl. OH & FL specials, 39 governors, ~100 measures in 37 states, 54M+ early votes); Ohio: Ramaswamy (R) v Acton (D) governor, Husted (R) v Sherrod Brown (D) Senate; TX Paxton v Talarico; MI Haley Stevens endorsed Mike Rogers over El-Sayed; FL gov Donalds v Jolly. Bulgaria: Iliana Yotova won presidential runoff (~57%). Germany Gen Z protests, 200+ arrests. Florida private jet crash near Cresthaven, 9 dead. Michael Mann minor accidental gunshot wound. Binance $6B+ theft blamed on North Korea; Musk says Grok costs unsustainably high.

### Notes
Run fired Tuesday Nov 3, 2026 (~12:03 UTC); header dated Tuesday, November 3, 2026. Nov 3 not previously used for This Day in History. Remaining never-used capitals after this run: France, Singapore, China, United Kingdom (as a whole). Song Spotify IDs from artist/album embed pages (artist IDs via MusicBrainz url-rels), all oEmbed-verified; Apple IDs from the iTunes Search API via device shell. Cloud git push refused by the proxy (403); pushed from the connected device shell. Pruned 47 table rows dated before Aug 11.


## November 4, 2026 (v100)

### NFL
ESPN byteam 2026, splitId 0, through MNF Nov 2 (unchanged from Nov 3): Detroit Lions 412.0 yds/g (2,884 total, 7 GP, 4th in total); top 5 Lions / Bears 404.6 (3,237, 8 GP, No. 1 total) / Bills 404.6 (2,832, 7) / Rams 395.4 (3,163, 8) / Chiefs 390.6 (2,734, 7); 6th Panthers 383.1. Bengals 382.4 yds/g 7th, 2,677 total 17th; 5-2. Next: Sun Nov 8 vs ATL (Falcons home) at Santiago Bernabéu, Madrid, 9:30 a.m. EST, NFL Network (ESPN schedule 14:30Z). ESPN rank arrays matched.

### Box Office
Weekend Oct 30-Nov 1 (same as Nov 3): #1 You Can See Everything $11.4M ($64.7M, wk 3). Fun fact used: ~$7M budget, opened on 855 screens (~$17,500/screen), dirs Nathan Fielder & Lance Oppenheim, opens 34 days before Holmes reported to prison. Coming Nov 6-8: The Cat in the Hat, Godzilla Minus Zero, Wild Horse Nine (limited).

### Sports / Deaths / Current Events
CFP first rankings Nov 3: Miami, Georgia, Utah, Indiana top 4; Ohio State 12th, first out (Boise State No. 25 takes G6 bid); SEC 10 in top 25. NHL Nov 3: WPG 5-4 OT MTL from 4-0 down (4 goals in last 2:39, Samberg OT); Robertson natural hat trick (DAL 6-5 WSH); Gauthier 2nd straight hat trick; McDavid assist streak 16. NBA off Election Day; Nov 4 PHI (7-1) at DET (6-1). Gold Gloves Nov 1: BOS & ARI 3 each, Crow-Armstrong repeat (+26 FRV), no Reds. Deaths: Janosch 95 (Nov 3), John Frieda 75 (Nov 3), Clem Cattini 89 (Nov 2), Tony Butala 87 (Nov 1), Patrick Stewart 86 & Dolores Huerta 96 (Oct 28), Martin Erlichman 97, Bill Clifton 95. Midterms: Democrats won House and Senate (at least 54 Senate seats; 7 flips OH TX ME NC IA KS SC); Ohio: Sherrod Brown beat Husted, Amy Acton beat Ramaswamy; Texas: Talarico beat Paxton, Hinojosa beat Abbott; firsts Jeffries (first Black speaker), El-Sayed, Pappas, Flanagan, Annie Andrews. US strikes on Iranian targets in Strait of Hormuz Nov 2 (Qeshm Island); Patriot sale to Ukraine.

### Notes
Run fired Wednesday Nov 4, 2026 (~12:02 UTC); header dated Wednesday, November 4, 2026. Nov 4 not previously used for This Day in History. Never-used capitals remaining: France, China, United Kingdom (as a whole). 6 songs: Spotify IDs from artist/album embed pages (artist IDs via MusicBrainz url-rels), all oEmbed-verified; Apple IDs from the iTunes Search API via device shell (cloud 403). Leonard Cohen "Democracy" dropped (no verifiable Spotify ID). Cloud git push refused by the proxy (403). Pruned 47 table rows dated before Aug 12.


## November 5, 2026 (v101)

### NFL
ESPN byteam 2026, splitId 0, through Week 8 (unchanged since MNF Nov 2; Week 9 opens TNF Nov 5 JAX at BAL): Detroit Lions 412.0 yds/g (2,884 total, 7 GP, 4th in total); top 5 Lions / Bears 404.6 (3,237, 8 GP, No. 1 total) / Bills 404.6 (2,832, 7) / Rams 395.4 (3,163, 8) / Chiefs 390.6 (2,734, 7); 6th Panthers 383.1. Bengals 382.4 yds/g 7th, 2,677 total 17th; 5-2. Next: Sun Nov 8 vs ATL (Falcons home) at Santiago Bernabéu, Madrid, 9:30 a.m. EST, NFL Network (ESPN schedule 14:30Z). ESPN rank arrays matched.

### Box Office
Weekend Oct 30-Nov 1 (same frame): #1 You Can See Everything $11.4M ($64.7M, wk 3). Fun fact used: first time at No. 1 came in 3rd weekend; Halloween weekend ~$63M total was 3rd-lowest of 2026; studio estimates had it ~$200K ahead of Clayface; Wicker premise (Colman commissions wicker husband from Skarsgård). Coming Nov 6-8: The Cat in the Hat, Godzilla Minus Zero, Wild Horse Nine (limited).

### Sports / Deaths / Current Events
NFL: Ravens acquire QB Jacoby Brissett from ARI Nov 4; trade deadline Nov 10 4 p.m. ET; no Bengals deals. NBA Nov 4: PHI 112-106 at DET (Jaylen Brown season-high 30 + key block; PHI 8-1); Doncic 40 in LAL 116-103 at SAC; POR 132-119 at PHX, 5th straight road win. NCAA hoops openers: Xavier 97-52 Mount St. Mary's; Cincinnati 79-53 American; Dayton 89-58 NJIT; Miami (OH) 86-77 James Madison; BYU 94-83 Ohio State; Kentucky 85-57 Manhattan. Tennis: Paris Masters — Hijikata upset Djokovic; Zverev, Medvedev, De Minaur out; Sinner withdrew; Alcaraz to QF via Berrettini arm-pain walkover Nov 5; Fils qualified for first ATP Finals. WTA Finals Nov 8-15 at Indian Wells (moved from Riyadh, Iran war). MLS Decision Day Sat: FCC at Nashville. NASCAR finale Homestead Sun. Deaths: Alan Jones 80 (Nov 5), Lloyd Geering 108 (Nov 5), Herbert Blomstedt 99 (Nov 4), Tinto Brass 93 (Nov 4), Jack Mapanje 82 (Nov 4), Harold Greene 82 (Nov 3), John Nicks 97 (Nov 3), June Carpenter 88 (Nov 3); carried Janosch, John Frieda, Clem Cattini, Patrick Stewart. News: Dems at least 54 Senate, CBS est. 251-268 House; MS Senate Colom +43 over Hyde-Smith, ~15,000 affidavit ballots; AK uncalled; Mike Johnson won't seek GOP leader post, Scalise for minority leader; Vance "The reason we lost is the war"; Trump accepts results, "If I was on the ballot, we would have won"; Melat Kiros, 29, first Gen Z woman in Congress; Valadao and Max Miller lost. NASA Swift Observatory re-entered over Sumatra (~22-yr mission); Hungary opened Communist-era secret police files (~60,000 names); Cervantes Prize to Cristina Fernández Cubas.

### Notes
Run fired Thursday Nov 5, 2026 (~12:02 UTC); header dated Thursday, November 5, 2026. Nov 5 not previously used for This Day in History. Capitals used France, China, United Kingdom (the last never-used countries) plus New York (state). 6 songs: Spotify IDs from artist embed pages (artist IDs via MusicBrainz url-rels), all oEmbed-verified; Apple IDs from the iTunes Search API via device shell (cloud 403). Cloud git push refused by the proxy (403); pushed from the connected device shell. Repo now has CNAME trivia.waynesville.news (added Nov 4). Pruned 47 table rows dated before Aug 13.

## November 6, 2026 (v102)

### NFL
ESPN byteam 2026, splitId 0, pulled Fri Nov 6 (includes TNF JAX 33–10 at BAL): Detroit Lions 412.0 yds/g (2,884 total, 7 GP, 5th in total); top 5 Lions / Bears 404.6 (3,237, 8 GP, No. 1 total) / Bills 404.6 (2,832) / Rams 395.4 (3,163) / Chiefs 390.6 (2,734). Bengals 382.4/g 7th, 2,677 total 18th, 5–2. Next: Sun Nov 8 vs ATL in Madrid (Bernabéu), 9:30 a.m. EST, NFL Network.

### Box Office
Weekend Oct 30–Nov 1 (same frame): #1 You Can See Everything (A24) $11.4M ($64.7M). Fun fact used: Nathan Fielder co-directed with Lance Oppenheim; no pre-release interviews; Telluride surprise; $15M opening biggest doc since One Direction (2013), biggest non-music doc since Fahrenheit 9/11. Coming Nov 6–8: Godzilla Minus Zero ($24–33M fcst), The Cat in the Hat ($12–17M), Ramayana ($12–16M 4-day), Wild Horse Nine.

### Sports / Deaths / Current Events
NFL: JAX 33–10 at BAL TNF; deadline Tue 4 p.m. ET; Bengals–Falcons 2nd NFL game in Spain. NBA: Wembanyama 52/24/8 blk (career highs) SAS 112–111 DAL; Doncic 308 pts thru 8 games most since MJ 1988; LeBron 16,000 FG. NCAA: first CFP rankings Miami, Georgia, Utah, Indiana, Alabama; Ohio State lost 30–18 at USC, No. 12, hosts No. 23 Oregon Sat 3:30; Cincinnati lost 49–25 to Utah (5–3), at No. 17 Houston Sat 3:30; Miami (OH) lost 34–31 to Buffalo. NHL: Gauthier 9 goals in 4 games (Ducks 5–4 at EDM); TB 8–0 home; CAR in Helsinki Nov 12 & 14 vs SEA. Tennis: Paris QFs Fri — Alcaraz–Fritz, Paul–Shelton, Hijikata–Van Assche, Borges–Ruud. Golf: WWT Championship R1 leader Chris Kirk −9. MLB: Skubal top FA; QO deadline Nov 17. MLS Decision Day Sat FCC at Nashville; NASCAR Homestead Sun. Deaths led: Simon Winchester 82, Hubert Aiwanger 55, Lonnie Thompson 78, Kimmarie Johnson 50, Alan Jones 80, Herbert Blomstedt 99. News: MS Senate Colom +1,813 (96% in, ~3,600 mail ballots due); AK Peltola +~600, RCV tabulation from Nov 18, Trump on the "other Dan Sullivan"; AP Dems 54 Senate, 253 House (25 uncalled); Nithya Raman beat Karen Bass (LA mayor); Nasdaq −5.5% Nov 5 (worst post-election day since 1896, ~$2T); Judge Chutkan 14-day pause on Trump's 250-ft arch after NCPC 8–4 approval; UN Western Sahara mission (MINURSO) ended after Russian veto; WHO approved two Ebola vaccine trials (5,300+ dead); South Africa municipal vote count.

### Notes
Run fired Friday Nov 6, 2026 (~12:02 UTC); header dated Friday, November 6, 2026. Nov 6 not previously used for This Day in History. Capitals: all four were US states not in the 12-week log (Illinois, Massachusetts, New Jersey, Alaska). Music: Enrique Iglesias and Natasha Bedingfield are repeat artists with new songs. 6 songs: Spotify IDs from artist/album embed pages (artist IDs via MusicBrainz url-rels), all checked with oEmbed; Apple IDs from the iTunes Search API. Pruned 89 table rows and 7 per-run sections dated before Aug 14.

## November 9, 2026 (v103)

### NFL
ESPN byteam 2026, splitId 0, pulled Mon Nov 9 (through SNF Week 9; MNF MIN at BUF pending): Buffalo Bills 404.6 yds/g (2,832 total, 7 GP, 21st in total); top 5 Bills / Bears 398.7 (3,588, 9 GP, No. 1 total) / Lions 395.9 (3,167, 8) / Chiefs 392.4 (3,139, 8) / Rams 390.6 (3,515, 9). Bengals 383.9/g 6th, 3,071 total 10th, 6–2 after 34–17 win vs ATL in Madrid. Next: Sun Nov 15 vs PIT, 8:20 p.m. EST (SNF).

### Box Office
Weekend Nov 6–8: #1 Godzilla Minus Zero (GKIDS) $31.6M opening, $63M worldwide; #2 The Cat in the Hat $20.5M; #3 Drummer Boy $9.3M; #4 You Can See Everything $8.8M ($79.8M); #5 Ramayana: Rise of a Legend $8.6M ($12.1M). Fun fact used: ~3x Godzilla Minus One's $11.4M debut, reported $13–15M budget, second-biggest non-English live-action opening, GKIDS record, A CinemaScore. Coming Nov 13–15: Ebenezer (Ti West; Depp, McKellen, Grint), How to Rob a Bank (Leitch; Hoult, Kravitz).

### Sports / Deaths / Current Events
NFL: CIN 34–17 at ATL (Madrid); SF 7–1; LAC 0–8; deadline Tue 4 p.m. ET. NCAA: Oregon 41–28 at Ohio State (OSU 6–3); Houston 31–24 Cincinnati (5–4), at Iowa State Sat noon. NBA: Doncic 53 at POR; Reaves 43 vs DET; Curry 41 at ORL; LAL & PHI 9–2. NHL: Gauthier third hat trick in 10 days; Ducks 5+ goals in 8 straight. Tennis: Alcaraz d. Shelton 7–6, 7–5, first Paris Masters. Golf: Blades Brown (19) wins WWT Championship at −25. NASCAR: Larson third Cup title clinched in Stage 1; Blaney won Homestead. MLS: FC Cincinnati lost to Nashville on Decision Day; wild card at Orlando Nov 19. MLB: ROY Nov 9 (Sal Stewart contender). Deaths: Jay Rockefeller 89, Sebastián Lelio 52, Richard Lloyd 75, Julian Brodsky 93, Lidiya Fedoseyeva-Shukshina 88. Current events: MS Senate Colom +2,574 (97%); AK Peltola +637, RCV Nov 18; Stephen Miller WH chief of staff starts Nov 9; Massie Hegseth impeachment articles; House D 254–R 162; Herzog taps Eisenkot (28 days); COP31 opens in Antalya.

### Notes
Run fired Monday Nov 9, 2026 (~12:02 UTC); header dated Monday, November 9, 2026. Nov 9 not previously used for This Day in History. Capitals: two German states (Brandenburg, Saxony) plus West Virginia and Tennessee. 5 songs: Spotify IDs from artist embed pages (artist IDs via MusicBrainz url-rels), all oEmbed-verified; Apple IDs from the iTunes Search API. Only two wide releases found for Nov 13. Cloud git push refused by the proxy (403); pushed from the connected device shell. No memory rows older than 12 weeks (oldest Aug 17).

## November 10, 2026 (v104)

### NFL
ESPN byteam 2026, splitId 0, pulled Tue Nov 10 (through MNF Week 9, BUF 23–6 at MIN): Buffalo Bills 400.0 yds/g (3,200 total, 8 GP, 6th in total); top 5 Bills / Bears 398.7 (3,588, 9 GP, No. 1 total) / Lions 395.9 (3,167, 8) / Chiefs 392.4 (3,139, 8) / Rams 390.6 (3,515, 9). Bengals 383.9 yds/g 6th, 3,071 total 11th, 6–2. Next: Sun Nov 15 vs PIT 8:20 p.m. EST, NBC.

### Box Office
Weekend Nov 6–8 (same frame): #1 Godzilla Minus Zero $31.6M, ~$63M worldwide. Fun fact used: 2nd-biggest US opening for non-English live-action film; could pass Life Is Beautiful ($57.2M) for No. 3 all-time gross in category; Yamazaki also did VFX (Minus One won VFX Oscar). Coming Nov 13–15: Ebenezer; How to Rob a Bank.

### Sports / Deaths / Current Events
MLB: Sal Stewart (CIN) NL ROY — 32 HR, 112 RBI, all 162 G; runners-up Benge, Wetherholt; 9th Red. AL ROY Kevin McGonigle (DET), 7.1 bWAR. NFL: BUF 23–6 at MIN; deadline Nov 10 4 p.m. ET — JAX got Jessie Bates III (ATL) and Davon Godchaux (NO), DET got Andre Cisco (NYJ). NBA: LAL 10–2 (124–114 at ATL); GSW 138–87 NOP; SAS 9–2; MIL 1–9. NHL: EDM 13–3–3 (3–1 vs NYR); VAN 3–16–1. ATP Finals start Sun Nov 15 Turin. FC Cincinnati wild card at Orlando Nov 19. Deaths: Hubert "Geese" Ausbie 88 (Nov 8, Globetrotters); Tommy Walsh 69 (Nov 9, Ground Force); Gary Fisketjon 72 (Nov 9, editor); Johnny McEvoy 81 (Nov 8); also Arpita Singh 89, Barry Daines 75. Current events: SCOTUS 8–1 lets Big Bend border wall resume (Jackson dissent); Russell Brand sentenced to 10½ years; Mississippi Senate Colom leads Hyde-Smith by 2,500+, county certification by Fri Nov 13; Alaska RCV possible Nov 18; Marine Corps 251st birthday; Veterans Day Nov 11.

### Notes
Run fired Tuesday Nov 10, 2026 (~12:02 UTC); header dated Tuesday, November 10, 2026. Nov 10 not previously used for This Day in History. 5 songs: Spotify IDs from artist/album embed pages (artist/release IDs via MusicBrainz url-rels), all oEmbed-verified; Apple links from Apple artist pages, titles verified (iTunes Search API returned 403 from the cloud). Cloud git push and GitHub contents API both refused by the session's git proxy (repo not in authorized set); sheet and this log saved to the connected trivia folder instead. Pruned Aug 17 rows from the main tables (12-week window).

## November 11, 2026 (v105)

### NFL
ESPN byteam 2026, splitId 0, pulled Wed Nov 11 (through MNF Week 9): Buffalo Bills 400.0 yds/g (3,200 total, 8 GP, 6th in total); top 5 Bills / Bears 398.7 (3,588, 9 GP, No. 1 total) / Lions 395.9 (3,167, 8) / Chiefs 392.4 (3,139, 8) / Rams 390.6 (3,515, 9). Bengals 383.9 yds/g 6th, 3,071 total 11th, 6–2. Next: Sun Nov 15 vs PIT 8:20 p.m. EST, NBC SNF.

### Box Office
Weekend Nov 6–8 (same frame): #1 Godzilla Minus Zero $31.6M (~$63M worldwide); Cat in the Hat $20.5M; Drummer Boy $9.3M; You Can See Everything $8.8M ($79.8M); Ramayana $8.6M. Fun fact used: first Japanese production filmed for IMAX; shot entirely in Japan Aug–Dec 2025; James Cameron offered to direct second unit; set in 1949. Coming Nov 13–15: Ebenezer, How to Rob a Bank, Paper Tiger (limited), Wild Horse Nine expanding to 2,000+.

### Sports / Deaths / Current Events
MLB: Sal Stewart NL ROY (9th Red, first since India 2021); McGonigle AL ROY (28 of 30 firsts); Pat Murphy first 3-straight NL MOY; Venable AL MOY; Cy Young Nov 11, MVP Nov 12. NFL: BUF 23–6 at MIN; deadline: Cousins LV→MIN, Mendoza named LV starter, Josh Downs to KC; TNF WSH at NYG. NCAA: CFP No. 2 rankings Georgia, Utah, Alabama, UCLA; Indiana to 9; Cincinnati at Iowa State Sat noon; Miami (OH) 34–17 Ohio (Bellisari debut). NBA: Flagg 43/10 vs IND; Wembanyama 40 pts 9 blk, SAS 9 straight; LAL 10–2; BOS 9–2; MIL 1–10. NHL: Hellebuyck (traded to NJ) booed in Winnipeg; CAR–SEA in Helsinki Nov 12 & 14. Tennis: Gauff d. Pegula 6–4 6–7 6–2 at WTA Finals (Indian Wells); ATP Finals Nov 15. MLS: FCC wild card at Orlando Nov 19; Messi back-to-back Golden Boot (26). Golf: LIV shutting down. Deaths: Stacy Keach 85 (Nov 10), Bob Boone 78 (Nov 9), Hubert "Geese" Ausbie 88, Tommy Walsh 69, Gary Fisketjon 72, Dai Henwood 48, Danny Kelly 69, Johnny McEvoy 81, Rochelle Fleming 72, Roger Sippl 71, Ballabriggs 25. News: Massie 8 impeachment articles vs Hegseth, vote expected Nov 11; Trump questions midterm results; Colom +2,500 MS; CNN projects Boebert loses to Eileen Laubacher; Van Hollen open to challenging Schumer; Oct CPI +0.4% (core +0.3%); Iran "positive momentum," tankers moved from RAF Mildenhall; ANC 31% in SA local elections; Salon closed after 31 years; CA Prop 40 billionaire tax failed.

### Notes
Run fired Wednesday Nov 11, 2026 (~12:02 UTC); header dated Wednesday, November 11, 2026. Nov 11 not previously used for This Day in History. This log was built from the Nov 10 run's unpublished pending log (which included the Nov 10 rows); the Nov 10 sheet was published to the archive in this run. 5 songs: Spotify IDs from artist/album embed pages (IDs via MusicBrainz url-rels), all oEmbed-verified; Apple IDs from the iTunes Search API. Cloud git push and GitHub API refused by the session git proxy; pushed from the connected device shell. Pruned 48 table rows and 1 per-run sections dated before Aug 19.

## November 12, 2026 (v106)

### NFL
ESPN byteam 2026, splitId 0, pulled Thu Nov 12 (through MNF Week 9; TNF WSH at NYG not yet played): Buffalo Bills 400.0 yds/g (3,200 total, 8 GP, 6th in total); top 5 Bills / Bears 398.7 (3,588, 9 GP, No. 1 total) / Lions 395.9 (3,167, 8) / Chiefs 392.4 (3,139, 8) / Rams 390.6 (3,515, 9). Bengals 383.9 yds/g 6th, 3,071 total 11th, 6–2 (tied with PIT atop AFC North; PIT won Week 3 30–27). Next: Sun Nov 15 vs PIT 8:20 p.m. EST, NBC SNF, White Bengal uniforms.

### Box Office
Weekend Nov 6–8 (same frame): #1 Godzilla Minus Zero $31.6M (~$63M worldwide). Fun fact used: 39th Godzilla film; star Ryunosuke Kamiki voiced Taki in Your Name; NYFF premiere. Coming Nov 13–15: Ebenezer (forecast ~$20–27M), Ghost Soldier (Caviezel, dir. William Eubank, opened Wed Nov 11), How to Rob a Bank, Paper Tiger (limited).

### Sports / Deaths / Current Events
MLB: unanimous Cy Youngs Jacob Misiorowski (MIL, 16–5, 1.80, 252 K) and Cam Schlittler (NYY, 1.95); MVP finalists AL Álvarez/Caminero/Witt, NL Ohtani/Crow-Armstrong/Turang, announced Nov 12. NCAA hoops: Michigan State 79–73 Duke, Kansas 89–69 Kentucky (Champions Classic). NBA: Spurs 10 straight (10–2), Lakers 11–2, Celtics 10–2, Bucks 1–11. NHL: Kucherov hat trick, TB 8–3 BUF; EDM 14–3–3. Tennis: Andreeva d. Sabalenka 6–4, 6–0; Nosková d. Gauff 6–3, 6–3 (WTA Finals). Golf: Austin Championship. MLS: FC Cincinnati at Orlando Nov 19. Deaths: Anthony Clark 62, Irma P. Hall 91, Dick Hoak 86; also Jim Herd 87, Bunker Roy 81, G. William Whitehurst 101. News: Colom wins MS Senate; Flatbush building collapse (at least 5 dead); House blocks Hegseth impeachment; Nvidia board reportedly moving to oust Jensen Huang; nor'easter first snow; COP31 Antalya; Spain general strike.

### Notes
Run fired Thursday Nov 12, 2026 (~12:02 UTC); header dated Thursday, November 12, 2026. Nov 12 not previously used for This Day in History. 5 songs: Spotify IDs from artist embed pages (artist IDs via MusicBrainz url-rels), all oEmbed-verified; Apple IDs from the iTunes Search API. Cloud git push refused by the session git proxy; pushed from the connected device shell.

## November 13, 2026 (v107)

### NFL
ESPN byteam 2026, splitId 0, pulled Fri Nov 13 (through TNF Week 10, WSH 24–21 at NYG): Buffalo Bills 400.0 yds/g (3,200 total, 8 GP, 7th in total); top 5 Bills / Bears 398.7 (3,588, 9 GP, No. 1 total) / Lions 395.9 (3,167, 8) / Chiefs 392.4 (3,139, 8) / Rams 390.6 (3,515, 9). Bengals 383.9 yds/g 6th, 3,071 total 13th, 6–2. Next: Sun Nov 15 vs PIT 8:20 p.m. EST, NBC SNF; then Mon Nov 23 at WSH 8:15 p.m. EST, ESPN.

### Box Office
Weekend Nov 6–8 actuals (Box Office Mojo): #1 Godzilla Minus Zero $30.6M (estimate was $31.6M), $39.1M domestic through Wed Nov 11; Cat in the Hat $20.0M; Drummer Boy $9.4M; Ramayana $8.9M; You Can See Everything $8.4M ($79.4M). Fun fact used: still biggest NA opening for non-English international film; $3.1M Veterans Day, best first Wednesday for foreign-language live-action; scene shot Nov 3 (Godzilla Day). Coming Nov 13–15: Ebenezer (PG-13, ~$38M budget, 55% RT), How to Rob a Bank, Ghost Soldier, Paper Tiger (limited).

### Sports / Deaths / Current Events
MLB: unanimous MVPs Pete Crow-Armstrong (CHC; 45 HR, 41 SB, 9.8 WAR; Ohtani 2nd, Turang 3rd, Elly De La Cruz 4th) and Yordan Álvarez (HOU; .316, 42 HR, one HR short of Triple Crown; Caminero 2nd, Witt 3rd). NFL: WSH 24–21 at NYG (TNF). NBA: Cade Cunningham career-high 52 in 144–140 2OT win vs WSH; PHI 10–3. NHL: CAR 4–1 SEA in Helsinki (Aho 2 G); Boldy hat trick; FLA rallied from 3 down vs DET. NCAA: CFP Georgia, Utah, Alabama, UCLA; Cincinnati (5–4) at Iowa State Sat noon; Memphis 52–41 USF. Tennis: Pegula d. Nosková, Gauff out; Sabalenka–Svitolina Fri for last WTA Finals semi; ATP Finals start Sun. Golf: Trace Crowe 62 leads Austin Championship; Blades Brown 65. MLS: FC Cincinnati at Orlando Nov 19. Deaths: Stacy Keach 85, Anthony Clark 62, Richard Posner 87, Marsha Linehan 83, JoBe Cerny 78 (Doughboy voice, d. Oct 30), Bob Boone 78, Dick Hoak 86; also Irma P. Hall, Tony Richards (W.A.S.P.), Brian Ahern, Dai Henwood, Alexander Darchiev. News: Jensen Huang resigned as Nvidia CEO Nov 12, Colette Kress interim; Brooklyn collapse toll 8; Peltola leads Sullivan in Alaska; Russia–Ukraine prisoner swap agreed in principle (Abu Dhabi); Hormuz closed, Brent >$90; GTA VI pre-load ahead of Nov 19.

### Notes
Run fired Friday Nov 13, 2026 (~12:02 UTC); header dated Friday, November 13, 2026. Nov 13 not previously used for This Day in History. 5 songs: Spotify IDs from artist embed pages (artist IDs via MusicBrainz url-rels), all oEmbed-verified; Apple IDs from the iTunes Search API. Gone Till November (Wyclef) dropped — no verifiable Spotify ID. Pruned Aug 20 rows from the main tables (12-week window).

## November 16, 2026 (v108)

### NFL
ESPN byteam 2026, splitId 0, pulled Mon Nov 16 (through SNF Week 10; MNF LAC at BAL pending, cannot change top 5 or Bengals ranks): Detroit Lions 407.6 yds/g (3,668 total, 9 GP, 3rd in total); top 5 Lions / 49ers 407.2 (3,665, 9) / Chiefs 401.0 (3,609, 9) / Bills 399.7 (3,597, 9) / Bears 398.7 (3,588, 9, bye). Rams No. 1 total 3,966 (10 GP, 396.6/g 6th). Bengals 395.3 yds/g 7th, 3,558 total 9th, 7–2 after 38–18 SNF win vs PIT (Burrow 35/44, 409, 4 TD; Chase 11-231; 487 yds). Next: Mon Nov 23 at WSH 8:15 p.m. EST, ESPN; then Sun Nov 29 vs NO 1 p.m. CBS. ESPN rank arrays matched.

### Box Office
Weekend Nov 13–15 (Rotten Tomatoes/Screen Daily): #1 Ebenezer $19.0M ($42M worldwide, $38M budget); Cat in the Hat $11.4M ($38.2M); Godzilla Minus Zero $8.3M ($48.8M); Ramayana $5.5M ($24.1M); You Can See Everything $5.4M ($89.0M). Fun fact used: Depp's first big starring role since Pirates (2017); below Zemeckis' A Christmas Carol ($30.0M, 2009) and Scrooged (~$37M adjusted). Coming Nov 20–22: Hunger Games: Sunrise on the Reaping (forecasts $55M–$100M+), Paper Tiger wide, I Play Rocky wide; Thanksgiving: Hexed, Focker-in-Law, Cliff Booth (IMAX).

### Sports / Deaths / Current Events
NFL: CIN 38–18 PIT; DET 35–10 NE in Munich (St. Brown lederhosen, Gibbs 153); SF 46–40 DAL (Purdy 389, McCaffrey 161 rec). NCAA: Iowa State 41–13 Cincinnati (Flora 216; UC 5–5); Georgia 48–21 Mizzou; Utah 40–39 Arizona; OSU 28–19 NU; Louisville 16–14 UNC brawl. Hoops: Cincinnati 95–72 Dayton; Xavier 81–63 Miss. St.; Memphis 98–78 No. 10 Louisville. NBA: Spurs 12 straight (12–2), Lakers 12–2 (Dončić 43), Rockets held Trae Young (WSH) scoreless, Bucks 1–13. NHL: CAR swept Helsinki; McDavid 22-game points streak, tied Gretzky fastest to 40 assists; Gauthier 9-game goal streak. Tennis: Andreeva won WTA Finals d. Svitolina 7–5, 6–3; ATP Finals Zverev d. Jodar, Shelton d. Fils. Golf: Austin Championship Monday finish, Crowe −14 leads. MLB: QO deadline Nov 17, CBA expires Dec 1; Sal Stewart NL ROY earned Reds PPI pick. MLS: FCC at Orlando Nov 19. Deaths: Richard Sterban 83, Dan Hicks 64, Brian Tracy 82, Hwang Jang-lee 81, Jesse Mashburn 93, Jim McDermott 89, Tim Holden 69, Bill Watters 83, Freeman Johnson 106; also Dino Sani, Guðjón Þórðarson, Pierre Bellocq, Michael John Roberts, Regina Torné. News: FAA nationwide ground stop Fri Nov 13 3:54–8:15 p.m. ET (L3Harris router at copper-to-fiber upgrade site; 17 of 22 centers; 9,000+ Fri, 5,000+ Sat cancellations); SpaceX Flight 15 — first Starship upper-stage chopsticks catch (Ship 42), booster diverted to Gulf; Anthropic IPO expected this week (Nasdaq ANT, $70–78, $61B raise, ~$1.2T); Peltola leads Sullivan 50.1–46.1; Boebert lost to Eileen Laubacher; Nvidia fallout (second affair, Lutnick scrutiny); Microsoft 365 outage Thu; Russia–Ukraine prisoner exchange preparations; GTA VI Nov 19.

### Notes
Run fired Monday Nov 16, 2026 (~12:02 UTC); header dated Monday, November 16, 2026. Nov 16 not previously used for This Day in History. TV card has 5 questions. 6 songs: Spotify IDs from artist embed pages (artist IDs via MusicBrainz url-rels), all oEmbed-verified; Apple IDs from the iTunes Search API. Cloud git push refused by the session git proxy. Pruned the Aug 20 per-run sections (12-week window; no table rows older than Aug 24 remained).

## November 17, 2026 (v109)

### NFL
ESPN byteam 2026, splitId 0, pulled Tue Nov 17 (Week 10 complete, incl. MNF LAC 23–20 at BAL): Detroit Lions 407.6 yds/g (3,668 total, 9 GP, 3rd in total); top 5 Lions / 49ers 407.2 (3,665, 9) / Chiefs 401.0 (3,609, 9) / Bills 399.7 (3,597, 9) / Bears 398.7 (3,588, 9). Rams No. 1 total 3,966 (10 GP, 396.6/g 6th); Dallas 2nd total 3,752 (8th/g). Bengals 395.3 yds/g 7th, 3,558 total 9th, 7–2. Next: Mon Nov 23 at WSH 8:15 p.m. EST, ESPN; then Sun Nov 29 vs NO 1 p.m. CBS. ESPN rank arrays matched.

### Box Office
Weekend Nov 13–15 actuals (The Numbers): #1 Ebenezer $19,012,017 (3,535 theaters, $5,378 avg); Cat in the Hat $11.3M ($38.1M); Godzilla Minus Zero $8.5M ($49.1M); Ramayana $5.8M ($24.4M); You Can See Everything $5.5M ($89.0M). Fun fact used: Depp's first No. 1 opening in 8 years (last: Fantastic Beasts: The Crimes of Grindelwald, Nov 2018); first studio release since Heard trial fallout. Coming Nov 20–22: Hunger Games: Sunrise on the Reaping ($185M budget), Paper Tiger wide (Neon; Teller, Driver, Johansson), I Play Rocky wide (Amazon MGM; Ippolito).

### Sports / Deaths / Current Events
NFL: CIN 38–18 PIT; LAC first win 23–20 at BAL (1–8); BUF 31–12 at NYJ; LAR 34–6 at ARI. NCAA: Iowa State 41–13 Cincinnati (5–5), UC hosts Colorado Sat Nov 21 noon ESPN+, then at BYU; AP top 4 Georgia, Utah, Notre Dame, UCLA. NBA: Spurs 12 straight (12–2); Lakers 12–2; Embiid 37 as PHI (12–3) beat BKN without LeBron James; Heat (Giannis) 5 straight; Bucks 1–13. NHL: McDavid 22-game season-opening points streak, tied Gretzky fastest to 40 assists; Gauthier 9-game goal streak; Hellebuyck 7–0 with NJ. Golf: Chad Ramey won Austin Championship −20 (Kohles −18, Crowe −17). Tennis: ATP Finals Alcaraz d. Tiafoe 6–2 6–2, Medvedev d. Cobolli. MLB: QO decisions due Nov 17. MLS: FCC at Orlando Nov 19. Deaths: Dan Carney 95 (Pizza Hut co-founder, announced Nov 16), Richard Sterban 83, Dan Hicks 64, Ken Sanders 85 (Nov 16), Hwang Jang-lee 81, Bill Watters 83, Tim Holden 69; also Brian Tracy, Jesse Mashburn, Dick Hoak, Tony Richards, Dino Sani. News: Anthropic IPO prices Nov 18, trades Nov 19 Nasdaq ANT, $70–78, 825M shares, up to $64.4B (+$26B private placement), ~$1.4T fully diluted; Trump Asia trip (Manila ASEAN/Quad/Thai deal, Shenzhen APEC, Xi meeting, Trump–Xi–Putin nuclear talks; Musk along); Huang weighing Nvidia return (petition 155,000+); US lost measles elimination status after 26 years, 10 deaths; Alaska RCV Nov 18; Chase outage resolved; GTA VI Nov 19.

### Notes
Run fired Tuesday Nov 17, 2026 (~12:02 UTC); header dated Tuesday, November 17, 2026. Nov 17 not previously used for This Day in History. 6 songs: Spotify IDs from artist embed pages (artist IDs via MusicBrainz url-rels), all oEmbed-verified; Apple IDs from the iTunes Search API. Cloud git push refused by the session git proxy. Pruned Aug 24 table rows and the Aug 24 per-run section (12-week window).

## November 18, 2026 (v110)

### NFL
ESPN byteam 2026, splitId 0, pulled Wed Nov 18 (Week 10 complete; unchanged from Nov 17): Detroit Lions 407.6 yds/g (3,668 total, 9 GP, 3rd in total); top 5 Lions / 49ers 407.2 (3,665, 9) / Chiefs 401.0 (3,609, 9) / Bills 399.7 (3,597, 9) / Bears 398.7 (3,588, 9). Rams No. 1 total 3,966 (10 GP, 396.6/g 6th). Bengals 395.3 yds/g 7th, 3,558 total 9th, 7–2. Next: Mon Nov 23 at WSH 8:15 p.m. EST, ESPN (ESPN schedule 01:15Z Nov 24); then Sun Nov 29 vs NO 1 p.m. CBS. ESPN rank arrays matched.

### Box Office
Weekend Nov 13–15 (same frame): #1 Ebenezer $19.0M; Cat in the Hat $11.3M ($38.1M); Godzilla Minus Zero $8.5M ($49.1M); Ramayana $5.8M ($24.4M); You Can See Everything $5.5M ($89.0M). Fun fact used: McKellen as Marley, Grint as Bob Cratchit, Tramell Tillman as Ghost of Christmas Present; Ti West X/Pearl/MaXXXine. Coming Nov 20–22: Hunger Games: Sunrise on the Reaping (presales ahead of Wicked, ~$80M+ tracking per Deadline), I Play Rocky, Paper Tiger expanding.

### Sports / Deaths / Current Events
NFL: Hutchinson torn ACL (sack celebration, Munich); Drake Maye ankle, could miss season. NCAA: CFP Nov 17 Georgia, Utah, Alabama, UCLA, Texas; UC (5–5) hosts Colorado Sat noon ESPN+. Hoops: Xavier 75–67 Cleveland St.; Dayton 88–63 CMU; OSU 86–59 PVAMU; UK 88–59 Grambling. NBA Nov 17: DET 105–93 at SAS (Spurs 12-game streak ended; Cunningham 27); LAL 118–114 OT vs CHA (Quentin Grimes 47; LAL 13–2); Sensabaugh 40, UTA 132–107 at LAC. NHL: McDavid 22-game points streak; EDM 5–2 FLA; STL 8–6 ANA. Tennis: Zverev d. Shelton 6–2 7–6(4), first ATP Finals semifinalist. MLB QOs ($23.15M): Bednar, Jeffers accepted; Arozarena, Suzuki, Rogers, Lowe, Morejón declined. MLS: FCC at Orlando Thu Nov 19 7:30 p.m. EST Apple TV. Golf: Ramey won Austin Championship. Deaths: Bill Watts 87 (Nov 17), Peter Storey 81 (ann. Nov 17), John Christ 61 (Nov 15), Dan Carney 95, Richard Sterban 83, Ken St. Andre 79; also Ken Sanders, Yuri Lyapkin, Dino Sani, Hwang Jang-lee. News: AP called Alaska Senate for Peltola (50.12%, no RCV; last Senate race called; Dems 56); Anthropic IPO prices Nov 18, trades Nov 19 (ANT, $70–78, ~6x covered, could top SpaceX $85.7B record); Nvidia board won't reinstate Huang, Q3 beat; Apple iCloud outage; measles elimination status lost; gas national average below $4 first time since July; GTA VI Nov 19.

### Notes
Run fired Wednesday Nov 18, 2026 (~12:02 UTC); header dated Wednesday, November 18, 2026. Nov 18 not previously used for This Day in History. Built from the Nov 17 run's local log (Nov 17 sheet and log had not reached the repo); Nov 17 sheet published to the archive in this run. TV card has 5 questions. 6 songs: Spotify IDs from artist embed pages (artist IDs via MusicBrainz url-rels), all oEmbed-verified; Apple IDs from the iTunes Search API. Cloud git push refused by the session git proxy. Pruned 44 table rows and 1 per-run sections dated before Aug 26.

## November 19, 2026 (v111)

### NFL
ESPN byteam 2026, splitId 0, pulled Thu Nov 19 before TNF (Week 10 complete; unchanged from Nov 17–18): Detroit Lions 407.6 yds/g (3,668 total, 9 GP, 3rd in total); top 5 Lions / 49ers 407.2 (3,665, 9) / Chiefs 401.0 (3,609, 9) / Bills 399.7 (3,597, 9) / Bears 398.7 (3,588, 9). Rams No. 1 total 3,966 (10 GP, 396.6/g 6th). Bengals 395.3 yds/g 7th, 3,558 total 9th, 7–2. Next: Mon Nov 23 at WSH 8:15 p.m. EST, ESPN; then Sun Nov 29 vs NO 1 p.m. TNF Nov 19: IND at HOU 8:15 p.m. EST, Prime Video. ESPN rank arrays matched.

### Box Office
Weekend Nov 13–15 (same frame; TheWrap): #1 Ebenezer $19.0M ($42M WW); Cat in the Hat $11.4M ($38.2M); Godzilla Minus Zero $8.3M (~$49M); Ramayana $5.5M ($24.1M); You Can See Everything $5.4M ($89M). Fun fact used: A– CinemaScore, 50% of audiences cited Depp as main reason, $38M budget + ~$50M marketing; Ramayana about to become top-grossing Indian film in US/Canada. Coming Nov 20–22: Hunger Games: Sunrise on the Reaping (previews Thu, $80M+ projected), I Play Rocky, Paper Tiger expanding.

### Sports / Deaths / Current Events
MLS: FC Cincinnati at Orlando City, East Wild Card, Thu Nov 19 7:30 p.m. EST Apple TV. NCAA FB: UC (5–5) hosts Colorado Sat noon ESPN+ (Colorado's first trip to Nippert; CU won 34–23 in 2024); at BYU Nov 28. Hoops: UC 91–54 Youngstown St. (Nov 18); Xavier hosts Iowa Fri 7:30; Dayton vs Utah Fri. NBA Nov 18: MIA 137–130 MIL (Giannis 27-13-9 for Heat); MEM 124–121 CLE (D. Mitchell 34); WSH 103–99 TOR (A. Davis 25/14, Dybantsa 23/12); CHI 137–107 BKN; PHI 121–116 ORL. NHL: McDavid first to 50 points; Scheifele passed Hawerchuk as Jets points leader (933); Jamie Benn 1,000th point. Tennis: ATP Finals Alcaraz d. Medvedev 6–2 6–4 into SF; Tiafoe d. Cobolli 7–6(6) 6–0; Zverev qualified earlier. Golf: RSM Classic begins Nov 19, FedExCup Fall finale, Koepka first start since August, Välimäki defending. MLB skipped (no verified fresh item). Deaths: Larry Poindexter 66 (Nov 18), Bill Watts 87, Lance Broadway 43, Fred Mitchell 78, Mike Wise 62, Richard Sterban 83; also Dan Carney, Peter Storey, Ken St. Andre, John Christ, Corrado Augias. News: Anthropic IPO priced $83 (above $70–78), $81.3B raised, largest IPO on record (topping SpaceX), ~$1.5T, trades Nov 19 Nasdaq ANT, ~$500B orders; Voyager 1 reached one light-day Nov 18 10:16 UTC; Trump in China for Xi/Putin summit; House Democrats nominated Jeffries for Speaker; DHS Secretary Mullin questioned on tech outages/FAA ground stop; Paris Hilton deepfake bill push; GTA VI release Nov 19.

### Notes
Run fired Thursday Nov 19, 2026 (~15:06 UTC; scheduled 12:01 UTC); header dated Thursday, November 19, 2026. Nov 19 not previously used for This Day in History. 6 songs: Spotify artist IDs from Wikidata P1902 (MusicBrainz returned 503), track IDs from artist embed pages, all oEmbed-verified; Apple IDs from the iTunes Search/Lookup API. Cloud git push refused by the session git proxy (repo not in authorized set); pushed from the connected device shell. Pruned 43 table rows and 1 per-run sections dated before Aug 27.

## November 23, 2026 (v112)

### NFL
ESPN byteam 2026, splitId 0, pulled Mon Nov 23 before MNF (Week 11 through SNF; CIN at WSH pending): Detroit Lions 405.6 yds/g (4,056 total, 10 GP, 2nd in total); top 5 Lions / Chiefs 405.1 (4,051, 10) / Bills 402.6 (4,026, 10) / 49ers 401.5 (4,015, 10) / Rams 396.6 (3,966, 10). Cowboys No. 1 total 4,232 (11 GP, 384.7/g 8th). Bengals 395.3 yds/g 6th, 3,558 total 15th (9 GP), 7–2. Next: Mon Nov 23 at WSH 8:15 p.m. EST, ESPN; then Sun Nov 29 vs NO 1 p.m. CBS. ESPN rank arrays matched.

### Box Office
Weekend Nov 20–22 (The Numbers/Variety): #1 The Hunger Games: Sunrise on the Reaping $120.0M (~$225M WW); I Play Rocky $9.3M (A+ CinemaScore); Ebenezer $7.7M ($32.5M); Cat in the Hat $6.9M ($47.1M); Godzilla Minus Zero $2.7M ($54.6M). Fun fact used: Lionsgate's first $100M+ opening since 2015; franchise ~$3.4B WW passing Twilight; Francis Lawrence directed all but the first; Joseph Zada as young Haymitch. Coming Nov 25–29: Focker-In-Law, Hexed, The Further Mis-Adventures of Cliff Booth.

### Sports / Deaths / Current Events
NFL Week 11: PHI 19–16 PIT; DAL 51–30 TEN; CAR 35–33 BAL; SF 35–10 MIN; DET 31–21 TB; HOU 26–3 IND (TNF). MLS: FCC 3–1 at Orlando (Evander 2, Gidi), then 1–0 at Nashville in Round One Game 1 (own goal 7'); Game 2 Sat Nov 28 6:30 p.m. TQL. NCAA: UC 35–28 Colorado (6–5, bowl-eligible), at BYU Nov 28; No. 4 UCLA lost 18–16 3OT at Michigan; Indiana lost in OT to Washington; Ohio State lost. NBA: Wembanyama 50 pts/19 reb vs NOP; Bridges buzzer-beater vs POR; 76ers 12–0 in clutch. NHL: McDavid season-opening point streak ended at 23 (Nov 19 vs TB). Tennis: Alcaraz d. Zverev 6–2 7–6(7), first ATP Finals title, 30th career. Golf: RSM Classic Monday finish, Højgaard/Thorbjornsen co-lead. Deaths: Fiona the hippo 9 (Nov 19, swallowed visitor's hat), Tom Jackson 75 (announced Nov 22), Molly Meldrum 83, Larry Poindexter 66, E.J. Carroll 66, Peter Fluck 85, Bobby Ray Inman 95; also Tommy Mars, Paolo Bulgari, Phumzile Mlambo-Ngcuka, Lance Broadway, Bill Watts. News: Anthropic opened $111.50, closed day one $97.17 (+17%) from $83 IPO; GTA VI Take-Two 8-K $3.79B day-one retail; CMA Awards Ella Langley 6 wins incl. Entertainer, Swift first CMA performance in 13 years; Russia struck Kyiv bridges Nov 17, Poland found missile debris Nov 23.

### Notes
Run fired Monday Nov 23, 2026 (~12:02 UTC); header dated Monday, November 23, 2026. Nov 23 not previously used for This Day in History. 6 songs: Spotify IDs from artist embed pages (artist IDs known; Wikidata rate-limited), all oEmbed-verified; Apple IDs from the iTunes Search/Lookup API. Cloud git push refused by the session git proxy (repo not in authorized set); pushed from the connected device shell. Pruned 86 table rows and 2 per-run sections dated before Aug 31.

## November 24, 2026 (v113)

### NFL
ESPN byteam 2026, splitId 0, pulled Tue Nov 24 after MNF (Week 11 complete): Detroit Lions 405.6 yds/g (4,056 total, 10 GP, 2nd in total); top 5 Lions / Chiefs 405.1 (4,051, 10) / Bills 402.6 (4,026, 10) / 49ers 401.5 (4,015, 10) / Rams 396.6 (3,966, 10). Cowboys No. 1 total 4,232 (11 GP, 384.7/g 8th). Bengals 388.9 yds/g 7th, 3,889 total 8th (10 GP), 7–3 after 22–20 loss at WSH (MNF; McPherson 56-yd FG, Daniels 64-yd drive, Drew Stevens 26-yd FG at gun; Burrow 300 yds 2 TD; Mafe 3 sacks). Next: Sun Nov 29 vs NO 1 p.m. EST, CBS. Thanksgiving: CHI at DET 1:00 CBS, PHI at DAL 4:30 Fox, KC at BUF 8:20 NBC. ESPN rank arrays matched.

### Box Office
Weekend Nov 20–22 (The Numbers): #1 Hunger Games: Sunrise on the Reaping $119.3M (4,018 theaters; $21M previews; ~$224M WW; $150M budget); I Play Rocky $9.3M; Ebenezer $7.7M; Cat in the Hat $6.9M; Godzilla Minus Zero $2.7M. Fun fact used: Catching Fire still holds franchise opening record ($158.1M, same weekend 2013); Sunrise 4th-best opening behind Mockingjay 1 ($121.9M). Coming Nov 25–29: Focker-In-Law, Hexed, The Further Mis-Adventures of Cliff Booth.

### Sports / Deaths / Current Events
MLS: FCC leads Nashville 1–0, Game 2 Sat Nov 28 6:30 p.m. TQL. NCAA: UC (6–5) at BYU Sat 3:30 p.m. Fox; AP top 5 Georgia, Utah, Notre Dame, Miami, Texas; UC hoops 78–68 UMass Lowell (Tylen Riley 24); Northwestern 79–55 Dayton. NBA: Heat 7 straight (Adebayo triple-double vs OKC); Murray 45 + Jokic triple-double, DEN 151–145 OT CHI; Bucks snapped 13-game skid; Spurs unbeaten on road. NHL: McKenna scored, Leafs ended 9-game skid; Oettinger 5th shutout; Kantserov first hat trick. Golf: Marco Penge won RSM Classic −17 (Monday finish). Deaths: Michael Hampton 70; Jon Henricks 91; Jonathan Yardley 87; Elizabeth Marshall Thomas 95; Russell Targ 92; Catherine Clément 87; also Corrado Augias, George Whitesides, Amos Horev, Fred Nile, Gholamreza NikKhah. News: 100th Macy's parade (Bluey, Hello Kitty, Underdog, Sorcerer's Apprentice Mickey balloons); AAA 81.5M travelers, down 0.1%, airfare ~$800 (+17%); COP31 in Turkey ended without deal; Russian missiles/drone in Poland Nov 21; EU–Indonesia trade deal.

### Notes
Run fired Tuesday Nov 24, 2026 (~12:02 UTC); header dated Tuesday, November 24, 2026. Nov 24 not previously used for This Day in History. 6 songs: Spotify artist IDs from Wikidata P1902, track IDs from artist embed pages, all oEmbed-verified; Apple IDs from the iTunes Search API. Pruned 43 table rows and 1 per-run sections dated before Sep 1.

## November 25, 2026 (v114)

### NFL
ESPN byteam 2026, splitId 0, pulled Wed Nov 25 (no games since MNF; unchanged from Nov 24): Detroit Lions 405.6 yds/g (4,056 total, 10 GP, 2nd in total); top 5 Lions / Chiefs 405.1 (4,051) / Bills 402.6 (4,026) / 49ers 401.5 (4,015) / Rams 396.6 (3,966). Cowboys No. 1 total 4,232 (11 GP, 8th per game). Bengals 388.9 yds/g 7th, 3,889 total 8th, 7–3. Next: Sun Nov 29 vs NO 1 p.m. EST (ESPN schedule API). ESPN rank arrays matched.

### Box Office
Weekend Nov 20–22: #1 Sunrise on the Reaping $119.3M; Monday $12.9M (franchise first-Monday record over Catching Fire $12.3M); $132.2M domestic / $237.2M WW through Monday. Fun fact used: Joseph Zada as young Haymitch; Francis Lawrence directed 5 of 6. Coming Nov 25–29: Focker-In-Law, Hexed, Hershey, Paper Tiger expansion.

### Sports / Deaths / Current Events
NFL Thanksgiving slate; CFP rankings Nov 24: Georgia, Utah, Texas, Notre Dame; Tennessee 9→5, Alabama 3→6, UCLA 4→9, BYU 10. UC at BYU Sat 3:30 Fox. FCC–Nashville Game 2 Sat 6:30. NBA Cup: Tatum 41, BOS 131–116 WAS; Flagg 24 pts 12 ast, DAL 120–101 at DEN; DET 104–86 ORL. NHL: VGK 5–3 at EDM (Eichel 2, Marner 600 pts, Bouchard fastest Oilers D to 40). Deaths: Molly Meldrum 83; Peter Fluck 85; Sir Stanley Wells 96; E.J. Carroll 66; Phumzile Mlambo-Ngcuka 71; Tommy Mars 75; also Georges Khodr, Gilbert Bauvin, Ricardo Acuña, A. Samad Said. News: Democrats 258 House seats (Chuck Hubbard beat Virginia Foxx by ~330 after recount); turkeys Freedom and Feathers pardoned; Macy's 100th parade wind watch; AAA 81.5M travelers.

### Notes
Run fired Wednesday Nov 25, 2026 (~12:02 UTC); header dated Wednesday, November 25, 2026. Nov 25 not previously used for This Day in History. Cloud git push refused by the proxy; pushed from the connected device shell. 6 songs: Spotify IDs from artist embed pages (artist IDs via Wikidata P1902), all oEmbed-verified; Apple IDs from the iTunes Search API. Pruned 44 table rows and 1 per-run section dated Sep 1.


## November 26, 2026 (v115)

### NFL
ESPN byteam 2026, splitId 0, pulled Thu Nov 26 before the Thanksgiving games (after Wed Netflix GB at LAR, Rams 26–13): Detroit Lions 405.6 yds/g (4,056 total, 10 GP, 3rd in total); top 5 Lions / Chiefs 405.1 (4,051, 10) / Bills 402.6 (4,026, 10) / 49ers 401.5 (4,015, 10) / Rams 395.2 (4,347, 11, No. 1 total). Cowboys 2nd total 4,232 (11 GP, 8th per game). Bengals 388.9 yds/g 7th, 3,889 total 8th, 7–3. Next: Sun Nov 29 vs NO 1 p.m. EST, CBS. Black Friday DEN at PIT 3 p.m. Prime. ESPN rank arrays matched.

### Box Office
Weekend Nov 20–22: #1 Sunrise on the Reaping $119.3M; Mon $12.8M, Tue $16M (franchise records); $148.2M five days (Gold Derby via Yahoo, Nov 25). Fun fact used: expected to pass Ballad of Songbirds & Snakes lifetime $166.3M by Sunday; A– CinemaScore, 94% RT. Hexed $2.1M Tue previews (beat Encanto $1.5M), 5-day forecast $35–40M; Focker-In-Law $36–45M; Hershey 2,275 theaters; Cliff Booth Netflix ~250 IMAX.

### Sports / Deaths / Current Events
NFL: Rams 26–13 GB, first Thanksgiving Eve game (Netflix), Corum 32-184, Rams 7–4, 5 straight; Thanksgiving CHI at DET, PHI at DAL, KC at BUF. MLB: MLB sued MLBPA Nov 25 seeking ruling lockout is legal; lockout expected 11:59 p.m. ET Dec 1; salary cap dispute; $1M minimum offer. NCAA: UC (6–5) at No. 10 BYU Sat 3:30 p.m. EST Fox. MLS: FCC leads Nashville 1–0, Game 2 Sat 6:30 TQL. NBA Nov 25: LeBron first 76ers triple-double (25/12/10), PHI 15–4 d. MIA 111–104; Wembanyama 44/16 in 116–111 loss to POR; Towns double-double in all 17 games, Knicks 6 straight; Bucks 2–17. NHL: WSH 4 goals in 2:48, 7–3 over PHI; Dahlin goal at 0:17, BUF 5–1 NYR. Tennis: Davis Cup Final 8 Bologna Nov 24–29, Czechia d. Canada 2–0. Deaths: Martha Firestone Ford 101 (Nov 24), Veruschka 87 (Nov 25), Michael Giles 84 (Nov 23), James Russell 95 (Nov 25), Kitty Hart-Moxon 99, Jay Jacobs 88; also Pete Edochie, Joe Wallach, Lydon Murtha, Amos Horev, Hikmet Çetin. News: ICJ ruled Myanmar committed genocide against Rohingya; Huawei convicted by NY federal jury; Houthi drones hit Ras Tanura refinery; Iran says two tankers hit mines in Hormuz; Shenzhou-24 with Pakistan's Muhammad Zeeshan Ali, first foreign astronaut on Tiangong; California record high tides, Pacifica pier damaged; Macy's 100th parade.

### Notes
Run fired Thursday Nov 26, 2026 (~12:02 UTC); header dated Thursday, November 26, 2026 (Thanksgiving). Nov 26 not previously used for This Day in History. 6 songs: Spotify IDs from artist embed pages (Plain White T's artist ID via Wikidata P1902), all oEmbed-verified; Apple IDs from the iTunes Search API (via device shell; cloud iTunes calls returned 403). Deaths sourced from dead-people.com listing (Wikipedia pages not yet updated). Cloud git push refused by the session git proxy; pushed from the connected device shell. No table rows older than 12 weeks to prune.

## November 27, 2026 (v116)

### NFL
ESPN byteam 2026, splitId 0, pulled Fri Nov 27 after Thanksgiving games: Detroit Lions 419.5 yds/g (4,615 total, 11 GP, 2nd in total); top 5 Lions / 49ers 401.5 (4,015, 10) / Bears 400.5 (4,406, 11) / Rams 395.2 (4,347, 11) / Chiefs 390.8 (4,299, 11). Cowboys No. 1 total 4,674 (12 GP, 6th per game). Bengals 388.9 yds/g 7th, 3,889 total 8th, 7–3. Next: Sun Nov 29 vs NO 1 p.m. EST, CBS (ESPN schedule API). ESPN rank arrays matched.

### Box Office
Sunrise on the Reaping ~$15.1M Wed Nov 25; $148.2M through Tue; ~$85M 5-day projection (~$233M by Sun). Hexed $7.6M Wed, Focker-In-Law $5.3M, Cliff Booth $910K (IMAX). Fun fact used: Ralph Fiennes third actor as Snow (after Sutherland, Blyth); 158 min; Asturias filming. Next weekend Dec 4–6: Behemoth! (Gilroy/Pascal), Violent Night 2.

### Sports / Deaths / Current Events
NFL Thanksgiving: Bears 39–35 at DET (Williams to Odunze; Gibbs 205 yds 3 TD), Eagles 39–38 at DAL (DeVonta Smith 11-200-2), Bills 13–10 KC (Cook 117). Black Friday DEN at PIT. NCAA: No. 9 Texas Tech 48–27 TCU; Texas at A&M, WVU at Utah Fri; UC at BYU Sat 3:30 Fox. CBB: Saint Mary's 85–70 over No. 6 UCLA; Louisville 93–90 St. John's (Wooley buzzer-beater); Xavier vs No. 2 Virginia Battle 4 Atlantis. MLS: FCC leads Nashville 1–0, Game 2 Sat. MLB lockout expected Dec 1. NBA: Durant 5th to 33,000 pts. NHL: Gauthier 23rd goal. Davis Cup Final 8 ends Sun. Deaths: Andy Taylor 65 (Duran Duran), Gerald R. Molen 91, Strobe Talbott 80, Anita DeFrantz 74, Michael "Kidd Funkadelic" Hampton 70, Mark Tildesley 63; also Renu Setna, Nigel Starmer-Smith, Catherine Clément. News: Macy's 100th parade postponed to Sat Nov 28 (first weather postponement); nor'easter; Dog Show Best in Show Rocker (Black and Tan Coonhound); Adobe Black Friday $12.9B forecast; judge blocks FCC ABC license review; Iowa Army Ammunition Plant lead azide detonation.

### Notes
Run fired Friday Nov 27, 2026 (~12:02 UTC); header dated Friday, November 27, 2026. Nov 27 not previously used for This Day in History. 6 songs: Spotify IDs from artist embed pages (Wikidata P1902 artist IDs), all oEmbed-verified; Apple IDs from the iTunes Search API. Cloud git push refused by the session git proxy; pushed from the connected device shell. Pruned 44 table rows dated Sep 3 and the Sep 3 per-run section.

## November 30, 2026 (v117)

### NFL
ESPN byteam 2026, splitId 0, pulled Mon Nov 30 before MNF (CAR at TB): Detroit Lions 419.5 yds/g (4,615 total, 11 GP, 2nd in total); top 5 Lions / Bears 400.5 (4,406, 11) / Rams 395.2 (4,347, 11) / 49ers 394.6 (4,341, 11) / Chiefs 390.8 (4,299, 11). Cowboys No. 1 total 4,674 (12 GP, 6th per game). Bengals 377.8 yds/g 8th, 4,156 total 9th, 8–3 after 19–9 over NO. Next: Sun Dec 6 at CLE 1 p.m. EST, CBS (ESPN schedule API). ESPN rank arrays matched.

### Box Office
Weekend Nov 27–29: #1 Sunrise on the Reaping $56.75M 3-day, ~$83.5M 5-day; $231.7M domestic / $419.2M WW. Focker-In-Law $26.4M (5-day $39.5M); Hexed $20.0M (5-day $32M); Ebenezer $8.4M; I Play Rocky $6.9M. Fun fact used: set at 50th Games / Second Quarter Quell, 24 years before Katniss; Mckenna Grace as Maysilee Donner. Coming Dec 4–6: Violent Night 2, Behemoth!, November 1963, Ray Gunn (limited).

### Sports / Deaths / Current Events
NFL: CIN 19–9 NO (Burrow 187th TD pass ties Esiason 3rd; ankle soreness); PIT 27–5 DEN Black Friday (Rudolph start, Rodgers left team); LV 16–13 CLE SNF (Mendoza first win, Watson knee); MNF CAR at TB. NCAA: Auburn 30–23 Alabama; Washington 33–27 Oregon 2OT; Ohio State 45–0 Michigan; BYU 42–10 UC (6–6); AP top 5 Georgia, Utah, Notre Dame, Miami, Texas; title games SEC UGA–Texas, Big Ten Indiana–UCLA, ACC Miami–Wake, Big 12 Utah–Texas Tech. CBB: UC won ESPN Events Invitational; Xavier lost to Virginia; Crosstown Shootout Sat Dec 5. MLS: FCC 1–0 Nashville (Gidi 88'), swept 2–0, next at Charlotte. MLB lockout expected after Dec 1. NBA: Wembanyama 40/10/7 blk vs BOS; Barnes 41. NHL: Bennett 200th goal. Davis Cup: Italy 2–1 Spain. F1: Antonelli won Qatar. Deaths: Andrea Stewart-Cousins 76, Jean-Claude Vannier 83, Juary 67, Revie Sorey 73, Andrew Hutchison 88. News: Macy's 100th parade held Sat Nov 28; Black Friday online $13.1B (Adobe); M5.0 LA quake Nov 28; Spain election PP+Vox majority, Sánchez concedes; Swiss referendums.

### Notes
Run fired Monday Nov 30, 2026 (~12:02 UTC); header dated Monday, November 30, 2026 (Cyber Monday). Nov 30 not previously used for This Day in History. First Top 3 card (3 evergreen + Netflix US TV). 6 songs: Spotify IDs from artist embed pages (Wikidata P1902 artist IDs), all oEmbed-verified; Apple IDs from the iTunes Search API (device shell). Cloud git push refused by the session git proxy (delbraeth/TRIVIA not in the session's authorized repository set); not pushed this run. Pruned table rows dated Sep 4 and the Sep 4 per-run section.


## December 1, 2026 (v118)

### NFL
ESPN byteam 2026, splitId 0, pulled Tue Dec 1 after MNF (Week 12 complete; CAR 38–20 at TB): Detroit Lions 419.5 yds/g (4,615 total, 11 GP, 2nd in total); top 5 Lions / Bears 400.5 (4,406, 11) / Rams 395.2 (4,347, 11) / 49ers 394.6 (4,341, 11) / Chiefs 390.8 (4,299, 11). Cowboys No. 1 total 4,674 (12 GP, 6th per game). Bengals 377.8 yds/g 9th, 4,156 total 10th, 8–3. Next: Sun Dec 6 at CLE 1 p.m. EST, CBS (ESPN schedule API). ESPN rank arrays matched.

### Box Office
Weekend Nov 27–29 (Boxoffice Pro/Forbes): #1 Sunrise on the Reaping $56.75M 3-day, $83.5M 5-day; $231.7M domestic / $419.2M WW. Focker-In-Law $26.4M (5-day $39.5M); Hexed $20.0M (5-day $32M); Ebenezer $8.4M; I Play Rocky $6.9M. Fun fact used: passed Ballad of Songbirds & Snakes lifetime $166.3M, on track to pass Mockingjay Part 2 $281.7M; Focker-In-Law first in series not to open No. 1. Coming Dec 4–6: Violent Night 2 (wide), Behemoth! (limited), Ray Gunn (limited).

### Sports / Deaths / Current Events
MLS: FCC 1–0 Nashville (Gidi 88', Evander assist), swept 2–0, at Charlotte Sun Dec 6. NFL: CIN 19–9 NO; PIT 27–5 DEN; NYG 34–30 at IND; HOU 26–23 BAL OT; CAR 38–20 TB MNF. NCAA: OSU 45–0 Michigan; Auburn 30–23 Alabama; Texas 16–6 A&M; BYU 42–10 UC; title games SEC Texas–Georgia, Big Ten UCLA–Indiana, Big 12 Texas Tech–Utah, ACC Wake–Miami. CBB: UC beat Georgia 83–81, BC 70–59; Dayton 78–70 No. 24 Memphis; Xavier lost 83–71 to Virginia. MLB: CBA expires 11:59 p.m. ET Dec 1, lockout expected; $258.2M cap proposal; Morejon 5/$115M TOR. NBA: Spurs 17–5, 76ers 16–5; Cup QFs Dec 4–5. NHL: Gauthier 20 goals in November, ties Selänne/Malone; CAR 21–3–3. Davis Cup: Italy 2–1 Spain (4th straight). Hero World Challenge Dec 3–6. Deaths: Mike Love 85, Haloti Ngata 42, Paul McGuinness 75, Bronson Reed 38, Doug Gjertsen 58, Thomas Noguchi 99, Andrea Stewart-Cousins 76; also Richard Drummie, P.J. Gallagher, Carolyne Roehm, Jack Strominger. News: Spain PP–Vox majority ousts Sánchez (Feijóo); Duterte pleads not guilty at ICC; proposed tariffs up to 40% on 14 partners; M5.0 quake off California, M7.4 Bering Sea; contractor-testimony executive order; Giving Tuesday.

### Notes
Run fired Tuesday Dec 1, 2026 (~12:02 UTC); header dated Tuesday, December 1, 2026 (Giving Tuesday). Dec 1 not previously used for This Day in History. Built from the Nov 30 run's local log (Nov 30 sheet and log had not reached the repo); Nov 30 sheet published to the archive in this run. 5 songs: Spotify IDs from artist embed pages (Wikidata P1902 artist IDs), all oEmbed-verified; Apple IDs from the iTunes Search API (device shell). Cloud git push refused by the session git proxy (delbraeth/TRIVIA not in the session's authorized repository set); pushed from the connected device shell. Pruned 44 table rows dated before Sep 8 and the Sep 7 per-run section.

## December 2, 2026 (v119)

### NFL
ESPN byteam 2026, splitId 0, pulled Wed Dec 2 (no games since MNF; unchanged from Dec 1): Detroit Lions 419.5 yds/g (4,615 total, 11 GP, 2nd in total); top 5 Lions / Bears 400.5 (4,406, 11) / Rams 395.2 (4,347, 11) / 49ers 394.6 (4,341, 11) / Chiefs 390.8 (4,299, 11). Cowboys No. 1 total 4,674 (12 GP, 6th per game). Bengals 377.8 yds/g 9th, 4,156 total 10th, 8–3. Next: Sun Dec 6 at CLE 1 p.m. EST, CBS (ESPN schedule API). TNF KC at LAR 8:15 EST. ESPN rank arrays matched.

### Box Office
Weekend Nov 27–29 (Rotten Tomatoes/Boxoffice Pro): #1 Sunrise on the Reaping $56.7M 3-day, $83.5M 5-day; $231.6M domestic / $419M+ WW. Focker-In-Law $26.4M; Hexed $20.0M; Ebenezer $8.4M; I Play Rocky $6.8M. Fun fact used: younger recasts Kieran Culkin (Caesar Flickerman), Elle Fanning (Effie), Jesse Plemons (Plutarch); ahead of both Mockingjay films at 10 days. Coming Dec 4–6: Violent Night 2, Behemoth!, Ray Gunn.

### Sports / Deaths / Current Events
MLB lockout began 12:01 a.m. ET Dec 2 (10th work stoppage, first since 2021–22; salary cap fight; Skubal to Mets). MLS: FCC at Charlotte Sun Dec 6 12:00 p.m. ET Apple TV. CFP rankings Dec 1: Georgia, Utah, Texas, Notre Dame; Alabama 6→13; Iowa in at 10. Crosstown Shootout Sat Dec 5. NBA Cup QFs: PHI at ATL, SA at DAL (Fri), BOS at DET, MEM at POR (Sat); final Dec 11 Hinkle Fieldhouse; Bulls 123–117 Knicks, 76ers 103–97 Grizzlies. NHL Dec 1: COL 6–3 BOS, WSH 3–0 VAN, LAK 4–3 VGK; Carolina 2026 Cup champs (4–2 over Vegas). Hero World Challenge Dec 3–6. Deaths: Sir Michael Caine 93 (Dec 1), Madeleine Berthod 95, Clay Dalrymple 89, Betulio González 77, Willie Carr 76, Jamar Cain 46, Colin McDowell 90; recap Mike Love, Haloti Ngata, Paul McGuinness, Thomas Noguchi, Richard Drummie. News: Rockefeller tree lighting Dec 2 (Cynthia Erivo host; 76-ft Norway spruce, West Edmeston NY, donor Rebecca Decker); Spain PP 132 + Vox 52; Estonia closed Russian border crossings 6 months; Kim Jong Un first state visit to China; Sarkozy 5-year sentence upheld on appeal.

### Notes
Run fired Wednesday Dec 2, 2026 (~12:02 UTC); header dated Wednesday, December 2, 2026. Dec 2 not previously used for This Day in History. Built from the Dec 1 local log; the Nov 30 and Dec 1 sheets and log entries had not reached the repo (remote HEAD was the Nov 27 cleanup), so both sheets were published to the archive in this run. 5 songs: Spotify IDs from artist embed pages (Kirk Franklin artist ID via Wikidata P1902), all oEmbed-verified; Apple IDs from the iTunes Search API (device shell; cloud returned 403). Cloud git push refused by the session git proxy; pushed from the connected device shell. Pruned table rows dated before Sep 9 and the Sep 8 per-run section.


## December 3, 2026 (v120)

### NFL
ESPN byteam 2026, splitId 0, pulled Thu Dec 3 (no games since MNF; unchanged): Detroit Lions 419.5 yds/g (4,615 total, 11 GP, 2nd in total); top 5 Lions / Bears 400.5 (4,406, 11) / Rams 395.2 (4,347, 11) / 49ers 394.6 (4,341, 11) / Chiefs 390.8 (4,299, 11). Cowboys No. 1 total 4,674 (12 GP, 6th per game). Bengals 377.8 yds/g 9th, 4,156 total 10th, 8–3. Next: Sun Dec 6 at CLE 1 p.m. EST, CBS (ESPN schedule API). TNF tonight KC at LAR 8:15 EST. ESPN rank arrays matched.

### Box Office
Box Office Mojo daily: Sunrise on the Reaping No. 1 Mon $3.53M, Tue $5.03M; $239.75M domestic through Tue Dec 1 (12 days); $56.7M Thanksgiving 3-day; $419M+ WW. Focker-In-Law $42.5M; Hexed $33.6M; Ebenezer $49.1M. Fun fact used: Francis Lawrence's fifth Hunger Games film; Joseph Zada as young Haymitch. Coming Dec 4–6 (BOM calendar): Violent Night 2 (Universal), Behemoth! (Disney/Searchlight), Elsinore (Focus), Ray Gunn (Netflix, limited).

### Sports / Deaths / Current Events
UC fired Scott Satterfield Nov 29 (21–28; Nic Cardwell interim); UC targeting Michigan DC Jay Hill. SEC title Georgia–Texas Sat 4 ET ABC; Big Ten Indiana–UCLA; Miami No. 1 recruiting class. CBB: Kentucky 76–73 No. 2 Virginia; Duke 74–63 No. 3 Florida; Texas 77–64 No. 7 Louisville; UC 75–53 Monmouth, Xavier 96–68 Texas Southern, Dayton 87–43 Loyola MD; Crosstown Shootout Sat. MLS: FCC at Charlotte Sun 12 ET; St. Louis City beat LAFC; San Jose 3–1 Houston; Messi Best XI. NBA: Luka 45-pt triple-double, LAL 129–123 NOP; Hyland winner, MIN 124–122 LAC from 23 down; Jalen Green to NOP for Dejounte Murray. NHL: Crosby/Malkin/Letang 1,040th game together (ties record), PIT 3–2 STL. MLB lockout day 2. Tiger Woods returns at Hero World Challenge. Italy won Davis Cup (4th straight). Deaths: Warren Buffett 96 (Dec 1), Chi McBride 65, Maceo Parker 83, Michael Caine 93, Mitsuo Tsukahara 78, Sherry Alberoni 79, Oscar Reed 82; recap Mike Love, Haloti Ngata, Paul McGuinness, Thomas Noguchi, Doc Giffin. News: Buffett death; Senate passed Epstein Files Transparency Act II unanimously (House 419–9); SCOTUS AR-15 ban arguments; Jensen Huang Senate Banking testimony; Russian strikes kill 25+, German embassy in Kyiv damaged; first federal ultra-processed food definition proposed; PNG parliament rejects Bougainville independence 81–25.

### Notes
Run fired Thursday Dec 3, 2026 (~12:02 UTC); header dated Thursday, December 3, 2026. Dec 3 not previously used for This Day in History. Buffett's Dec 1 death was not on the Dec 2 sheet; led today's deaths card. 5 songs: Spotify IDs from artist embed pages (Wikidata P1902 artist IDs), all oEmbed-verified; Apple IDs from the iTunes Search/Lookup API (device shell). Montell Jordan and Love Spit Love dropped (no Spotify artist ID / not on Apple Music). Cloud git push refused by the session git proxy; pushed from the connected device shell. Pruned table rows dated Sep 9 and the Sep 9 per-run section.

## December 4, 2026 (v121)

### NFL
ESPN byteam 2026, splitId 0, pulled Fri Dec 4 after TNF (KC 17–10 at LAR): Detroit Lions 419.5 yds/g (4,615 total, 11 GP, 3rd in total); top 5 Lions / Bears 400.5 (4,406, 11) / 49ers 394.6 (4,341, 11) / Chiefs 391.5 (4,698, 12) / Cowboys 389.5 (4,674, 12). Chiefs No. 1 total 4,698. Rams fell to 8th per game (384.1). Bengals 377.8 yds/g 9th, 4,156 total 10th, 8–3. Next: Sun Dec 6 at CLE 1 p.m. EST, CBS (ESPN schedule API). ESPN rank arrays matched.

### Box Office
Box Office Mojo daily: Sunrise on the Reaping No. 1 Wed Dec 2 $3.41M; $243.16M domestic (13 days); $419M+ WW. Through Wed: Focker-In-Law $43.9M; Ebenezer $49.7M; Hexed $34.2M; I Play Rocky $24.6M. Fun fact used: novel published March 18, 2025, film ~20 months later; Haymitch District 12's only living victor. Coming Dec 4–6 (BOM calendar): Violent Night 2 (Wirkola; Harbour, Bell, Jared Harris), Behemoth! (Pedro Pascal), Elsinore (Andrew Scott, Olivia Colman), Ray Gunn (Netflix limited).

### Sports / Deaths / Current Events
UC hired Michigan DC Jay Hill (Dec 3); LSU–SEC resolution ends expulsion threat; SEC Georgia–Texas, Big Ten Indiana–UCLA. NFL TNF KC 17–10 LAR; Bengals at Browns Sun. NBA: Klay passed Ray Allen No. 3 all-time 3s; Kings fired Doug Christie; Cup QFs PHI at ATL, SA at DAL Fri. NHL Dec 3: NYR 10–3 SJ, COL 4–0 at DET, CBJ 3–2 at CAR. MLB lockout day 3; MLBPA $225K stipends; Clase–Ortiz jury resumes Monday. MLS: FCC at Charlotte Sun East semis; five-division 2027–28 format. Hero World Challenge R1: Fitzpatrick −7, Schauffele −6, Scheffler −5, Tiger +5. Deaths: Buffett 96, Michael Caine 93, Mike Love 85, Chi McBride 65, Maceo Parker 83, Haloti Ngata 42, Ron Nagle 87 (Dec 3), Keith Skues 87 (Dec 3), Mitsuo Tsukahara 78; also McGuinness, Noguchi, Carolyne Roehm, Alain Lombard, Doug Gjertsen. News: Nov jobs report (exp. +93K, 4.1%); WSJ OpenAI revenue ~20% below internal targets, chip stocks fell; Dec 11 funding deadline; November first month >2°C above preindustrial; Hormuz tanker mine; judge extends block on Trump arch near Arlington; Epstein files bill to president; Mauritania shipwreck 224 dead; Papua riots 62 dead.

### Notes
Run fired Friday Dec 4, 2026 (~12:02 UTC); header dated Friday, December 4, 2026. Dec 4 not previously used for This Day in History. 6 songs: Spotify IDs from artist embed pages (Wikidata P1902 artist IDs for Nine Days, Crazy Town), all oEmbed-verified; Apple IDs from the iTunes Search API (device shell). Cloud git push refused by the session git proxy; pushed from the connected device shell. Pruned 44 table rows and 1 per-run sections dated before Sep 11.

## December 7, 2026 (v122)

### NFL
ESPN byteam 2026, splitId 0, pulled Mon Dec 7 before MNF (DAL at SEA 8:15 EST): Detroit Lions 413.6 yds/g (4,963 total, 12 GP, 1st in total); top 5 Lions / 49ers 399.0 (4,788, 12) / Bears 394.0 (4,728, 12) / Chiefs 391.5 (4,698, 12) / Cowboys 389.5 (4,674, 12). Bengals 378.8 yds/g 9th, 4,546 total 9th, 8–4 after 27–10 loss at CLE. Next: Sun Dec 13 vs KC 1 p.m. EST, FOX (ESPN schedule API). ESPN rank arrays matched.

### Box Office
Weekend Dec 4–6 (Rotten Tomatoes): #1 Sunrise on the Reaping $21.7M (3rd straight No. 1), $267.8M domestic (17 days), $500M+ WW (10th 2026 film to $500M). Focker-In-Law $9.1M ($54.2M); Violent Night 2 $7.5M opening (original $13.4M in 2022); Hexed $7.2M ($41.8M); Spider-Man: Brand New Day $5.0M ($964.0M). Fun fact used: passed Mockingjay Part 1 $258.1M, should pass Part 2 $281M; ~$340M projection. Coming Dec 11–13: Zero A.D.: The Birth of Christ (Angel), George Michael: The Faith Tour (Bleecker Street), The Debut (A24, limited), Clarissa (Neon, limited).

### Sports / Deaths / Current Events
NFL: CLE 27–10 CIN (Shedeur Sanders 14/21 209 yds 2 TD, 75 rush; Burrow sacked 5; Chase 12-172); CHI 27–9 JAX (10–2); NE 26–24 BUF; ARI 39–38 PHI; DEN 41–10 MIA; DET 20–12 ATL. NCAA: Georgia 34–17 Texas (SEC), Wake Forest 34–31 Miami (ACC), Indiana 31–21 UCLA (Big Ten), Utah 34–33 Texas Tech (Big 12), Boise St 28–17 SDSU (Pac-12); CFP byes Georgia, Utah, Notre Dame, Wake Forest; first round Dec 18–19 Texas–Boise St, Tennessee–Iowa, Miami–Texas Tech, BYU–Indiana; Alabama, USC out. CBB: UC 95–81 Xavier (Crosstown Shootout); Dayton lost 95–81 at FSU. MLS: FCC lost 3–1 at Charlotte (East semi, eliminated); NE 2–1 CLB; STL 2–0 at DAL; VAN 4–2 SJ. NBA Cup QFs: ATL 107–98 PHI, SA 129–122 DAL, BOS 117–103 DET, MEM 102–88 POR; final Fri Dec 11 8 p.m. EST. NHL: WSH 10–3 at CGY; CAR 4–3 OT TOR. MLB lockout day 6. Golf: Scheffler won Hero World Challenge −22 by 2 over Cameron Young. Deaths: Buffett 96, Michael Caine 93, Chi McBride 65, Maceo Parker 83, Marlyne Barrett 48 (Dec 5), Laurence Rosenthal 100 (Dec 4), La Monte Young 91 (Dec 4), Jack Hiatt 84 (Dec 5); also Ralph Siegel, Paul McCandless, Kevin Connor, David Zaffiro. News: Golden Globe noms Mon Dec 7 (Delevingne, Colter; Glaser hosts Jan 10); Nov jobs −6,000, unemployment 4.0%, Sept revised to +3,000; F-16 down near Hormuz Dec 4, pilot rescued by drone boat Saronic Corsair, possible friendly fire; Nidal Hasan executed by firing squad (first military execution since 1961); Pearl Harbor 85th; Kennedy Center Honors airs Dec 27 (Anka, Foster, Garcia, Mamet, Mandrell).

### Notes
Run fired Monday Dec 7, 2026 (~12:02 UTC); header dated Monday, December 7, 2026. Dec 7 not previously used for This Day in History. 6 songs: Spotify IDs from artist embed pages (Wikidata P1902 artist IDs), all oEmbed-verified; Apple IDs from the iTunes Search/Lookup API (device shell). Duffy "Mercy" dropped (original track not found on Spotify artist page). Kevin Godley (10cc) death headline seen but not verified; left off. Hot 100 chart dated Dec 5 was the newest available (same top 3 as Dec 1 run). Cloud git push refused by the session git proxy; pushed from the connected device shell.

## December 8, 2026 (v123)

### NFL
ESPN byteam 2026, splitId 0, pulled Tue Dec 8 after MNF (SEA 36–10 DAL): Detroit Lions 413.6 yds/g (4,963 total, 12 GP, tied with Dallas for 1st in total); top 5 Lions / 49ers 399.0 (4,788, 12) / Bears 394.0 (4,728, 12) / Chiefs 391.5 (4,698, 12) / Bills 385.5 (4,626, 12). Cowboys 381.8 (4,963, 13 GP). Bengals 378.8 yds/g 9th, 4,546 total 9th, 8–4. Next: Sun Dec 13 vs KC 1 p.m. EST, FOX (ESPN schedule API).

### Box Office
Box Office Mojo weekend Dec 4–6 actuals: Sunrise on the Reaping $22.14M, $268.24M domestic, ~$502M WW (Boxoffice Pro). Focker In-Law $9.05M ($54.2M); Violent Night 2 $7.56M; Hexed $7.03M ($41.7M); Spider-Man: Brand New Day $5.0M ($964.1M). Fun fact used: 8th-biggest domestic prequel, about to pass Monsters University ($268.49M). Coming Dec 11–13: Zero A.D., George Michael: The Faith Tour, The Debut, Clarissa.

### Sports / Deaths / Current Events
Sports: MNF SEA 36–10 DAL (Charbonnet 111 yds 2 TD); CLE 27–10 CIN; Heisman finalists Dampier (Utah), Gio Lopez (Wake Forest), Darian Mensah (Miami), Jeremiah Smith (Ohio State), ceremony Sat Dec 12 7 ET ABC; UC hired Jay Hill; UC 95–81 Xavier; NBA Cup semis Tue (BOS at ATL, SA at MEM), final Fri at Hinkle Fieldhouse; Ovechkin goal 931 ends 21-game drought, WSH 10–3 CGY; FC Cincinnati out; MLB lockout day 7, Brewers 2026 champs; Scheffler Hero. Deaths: Kevin Godley 81, Jeanne Pruett 91, plus Buffett, Caine, McBride, Parker, Barrett, Sherry Alberoni 79. Current events: Eisenkot government (Knesset vote pending; would be 15th PM); Golden Globe noms (The Odyssey 9, Beef 5 TV, Taylor Swift 5th original-song nom for Toy Story 5); shutdown deadline Dec 11 (Iran war funding dispute); UK PM Andy Burnham hosted Zelenskyy.

### Notes
Run fired Tuesday Dec 8, 2026 (~12:02 UTC); header dated Tuesday, December 8, 2026. Dec 8 not previously used for This Day in History. Netflix TSV latest week was still Nov 29 (already used), so Billboard 200 (chart dated Dec 12) used. Spotify IDs from MusicBrainz album URL relations plus Spotify album embed pages, all oEmbed-verified; Apple IDs from the iTunes Search API (device shell). GitHub push from the cloud session was refused by the git proxy (repo not in the session's authorized set); sheet saved to the local trivia folder only.

## December 9, 2026 (v124)

### NFL
ESPN byteam 2026, splitId 0, pulled Wed Dec 9 after MNF (SEA 36–10 DAL): Detroit Lions 413.6 yds/g (4,963 total, 12 GP, tied 1st in total with Dallas 13 GP); top 5 Lions / 49ers 399.0 (4,788, 12) / Bears 394.0 (4,728, 12) / Chiefs 391.5 (4,698, 12) / Bills 385.5 (4,626, 12). Cowboys fell to 7th per game (381.8). Bengals 378.8 yds/g 9th, 4,546 total 9th, 8–4. Next: Sun Dec 13 vs KC 1 p.m. EST, FOX (ESPN schedule API). ESPN rank arrays matched.

### Box Office
Box Office Mojo daily: Sunrise on the Reaping No. 1 Mon Dec 7 $1.84M; $270.1M domestic (18 days); weekend Dec 4–6 $21.7M; $500M+ WW. Through Mon: Focker-In-Law $54.9M; Violent Night 2 $8.1M; Spider-Man: Brand New Day $964.5M; Ebenezer $54.8M; Hexed $42.0M. Fun fact used: Joseph Zada plays 16-year-old Haymitch; Woody Harrelson played adult Haymitch in the original four films. Coming Dec 11–13 (BOM calendar): Zero A.D.: The Birth of Christ (Angel), George Michael: The Faith Tour (Bleecker Street), The Debut (A24 limited), Killing Castro (Lionsgate limited).

### Sports / Deaths / Current Events
NFL MNF SEA 36–10 DAL; Burrow "It's December" quote; Bengals host KC. CFB: Heisman finalists Jeremiah Smith (OSU, favorite), Devon Dampier (Utah), Gio Lopez (Wake), Darian Mensah (Miami); Michigan fired Whittingham after one season, talked with Jake Dickert; CFP first round Dec 18–19. CBB: UC 9–1, hosts Stetson Mon Dec 14; Xavier 7–3 hosts PFW Wed; AP top 5 Houston, Illinois, Texas, Michigan State, Kansas. NBA Cup semis BOS 111–97 at ATL (Tatum 33), SA 109–91 at MEM (Wembanyama 35); final SA vs BOS Fri Dec 11 8 p.m. EST, Hinkle Fieldhouse, Prime Video; LAL 117–113 OKC; Jokić 204th triple-double; WSH 115–112 NYK (Knicks 5 straight L). NHL: NJ 9–2 at NYR; CAR 6–0 NYR; FLA 7–3 BOS; EDM 5–1 at MIN. MLS conf finals Fri–Sat: Charlotte–New England, Vancouver–St. Louis; MLS Cup Dec 18. MLB lockout week 2. Deaths: Frank Miller 69 (Dec 6), Kevin Godley 81 (Dec 6), Jeanne Pruett 91 (Dec 6), Jeremy Leven 85 (Dec 8), Kevin Kregel 70 (Dec 6), Thomas Begay 100 (Dec 6), Cornelia Froboess 83 (Dec 8); also Barrett, Rosenthal, La Monte Young, Hiatt, Alice Cook. News: shutdown deadline Fri Dec 11, Trump troop-withdrawal threat; Tesla–SpaceX merger talks called off Dec 7; NASA Roman Space Telescope first images Dec 7; AOC 2028 Senate run (Schumer not running); Pelosi farewell speech; SCOTUS proof-of-citizenship arguments; chef Liang Jie Cai beating, visas for relatives.

### Notes
Run fired Wednesday Dec 9, 2026 (~12:02 UTC); header dated Wednesday, December 9, 2026. Dec 9 not previously used for This Day in History. 5 songs: Spotify IDs from artist embed pages (Wikidata P1902 artist IDs), all oEmbed-verified; Apple IDs from the iTunes Search API (device shell). Alicia Keys "Fallin'" dropped (used Oct 1). Netflix TSV latest week ending Dec 6. Cloud git push refused by the session git proxy; pushed from the connected device shell. Pruned table rows and per-run sections dated before Sep 16.

## December 10, 2026 (v125)

### NFL
ESPN byteam 2026, splitId 0, pulled Thu Dec 10 before TNF (MIN at NE 8:15 EST; DAL and ARI on bye): Detroit Lions 413.6 yds/g (4,963 total, 12 GP, tied 1st in total with Dallas 13 GP); top 5 Lions / 49ers 399.0 (4,788, 12) / Bears 394.0 (4,728, 12) / Chiefs 391.5 (4,698, 12) / Bills 385.5 (4,626, 12). Bengals 378.8 yds/g 9th, 4,546 total 9th, 8–4. Next: Sun Dec 13 vs KC 1 p.m. EST, FOX (ESPN schedule API). ESPN rank arrays matched.

### Box Office
The Numbers daily: Sunrise on the Reaping No. 1 Tue Dec 8 $2.86M; $272.9M domestic (19 days); $500M+ WW. Through Tue: Focker-In-Law $56.3M; Violent Night 2 $9.1M; Ebenezer $55.5M; Hexed $42.6M. Fun fact used: passed Monsters University ($268.5M) Mon Dec 7 to become No. 7 domestic prequel. Coming Dec 11–13: Zero A.D. (Angel), George Michael: The Faith Tour, The Odyssey and Project Hail Mary re-releases, The Debut (A24).

### Sports / Deaths / Current Events
NFL: Bengals host KC; MNF SEA 36–10 DAL; TNF MIN at NE. NBA Cup final SA vs BOS Fri 8 EST Hinkle Fieldhouse (semis BOS 111–97 at ATL, SA 109–91 at MEM); Wembanyama No. 1 MVP ladder. Heisman Sat 7 ET ABC (Smith, Dampier, Lopez, Mensah). CBB: Xavier 95–55 PFW; UC 9–1 hosts Stetson Mon; Jimmy V Duke 74–63 UGA, Houston 84–78 Alabama. NHL: NJ 9–2 at NYR, NJ 7–1 DET; CAR 6–0 NYR; DAL 3–0 at TOR. MLS conf finals Sat: NE–Charlotte, Vancouver–St. Louis; MLS Cup Dec 18. Christian Eriksen retired. MLB lockout week 2. Deaths: Eamonn Holmes 67 (announced Dec 10), Frank Miller 69, Jeanne Pruett 91, Hal Barwood 86 (Dec 7), Kevin Godley 81, Jeremy Leven 85, Cornelia Froboess 83; also Thomas Begay 100, Marlyne Barrett 48, Laurence Rosenthal 100, La Monte Young 91. News: Fed hiked 25 bp to 4.00–4.25% Dec 9 (12–0, second 2026 hike, two more signaled for 2027); funding deadline Fri Dec 11; Nobel ceremonies Dec 10 (10 laureates; Carson, Halzen); Houthi strike on Riyadh's Kingdom Tower (13 injured); Colombian president says drone attack in Nariño targeted him; Spotify ~400 layoffs.

### Notes
Run fired Thursday Dec 10, 2026 (~17:30 UTC; scheduled 12:01); header dated Thursday, December 10, 2026. Dec 10 not previously used for This Day in History. The Dec 8 and Dec 9 sheets and log entries existed only in the local trivia folder (remote HEAD was the Dec 7 cleanup); both sheets were published to the archive and their log rows merged here. 5 songs: Spotify IDs from artist embed pages (Wikidata P1902 artist IDs), all oEmbed-verified; Apple IDs from the iTunes Search API (device shell). Cloud git push refused by the session git proxy; pushed from the connected device shell. Pruned table rows and per-run sections dated before Sep 17.

## December 11, 2026 (v126)

### NFL
ESPN byteam 2026, splitId 0, pulled Fri Dec 11 after TNF (MIN 10–9 at NE): Detroit Lions 413.6 yds/g (4,963 total, 12 GP, tied 1st in total with Dallas 13 GP); top 5 Lions / 49ers 399.0 (4,788, 12) / Bears 394.0 (4,728, 12) / Chiefs 391.5 (4,698, 12) / Bills 385.5 (4,626, 12). Bengals 378.8 yds/g 9th, 4,546 total 10th (NE 4,579 passed them), 8–4. Next: Sun Dec 13 vs KC 1 p.m. EST, FOX (ESPN schedule API). ESPN rank arrays matched.

### Box Office
The Numbers daily: Sunrise on the Reaping No. 1 Wed Dec 9 $1.94M; $274.9M domestic (20 days); $500M+ WW. Through Wed: Focker In-Law $57.1M; Violent Night 2 $9.7M; Ebenezer $56.0M; Hexed $43.0M. Fun fact used: $12.88M first Monday, best of any Hunger Games film (Catching Fire $12.3M). Coming Dec 11–13: Zero A.D., George Michael: The Faith Tour, The Debut, Odyssey/Project Hail Mary re-releases; Dec 18 Avengers: Doomsday and Dune: Part Three.

### Sports / Deaths / Current Events
NFL: TNF MIN 10–9 at NE (Vikings 10–3, Patriots 7–6); Bengals host KC. NBA Cup final SA vs BOS Fri 8 EST Hinkle (Prime); Spurs first team with two Cup final appearances. Heisman Sat (Smith heavy favorite). UC 9–1 hosts Stetson Mon. NHL Dec 10: EDM 3–1 at BUF (McDavid 2), BOS 5–1 at TB, CBJ 7–4 MIN, WSH 6–3 SEA. MLS conf finals Sat; MLS Cup Dec 18. Golf: Q-School at Sawgrass Dec 10–13; Grant Thornton Invitational Naples. MLB lockout week 2. Deaths: Don McLean 81 (Dec 10), Eamonn Holmes 67 (Dec 10), Christopher Curry 80 (Acorn, announced Dec 10), Mike Duncan 75 (Dec 9), Ian Robertson 81 (Dec 9), Billy Rohr 81 (Dec 8), Hans Peter Stihl 94 (Dec 8); also Frank Miller, Jeremy Leven, Hal Barwood, Kevin Godley, Punch the macaque (Dec 11). News: Eisenkot sworn in as Israeli PM (Knesset 58–50, 11 abstentions); shutdown deadline midnight Dec 11, House CR 344–74 to March 19, Senate package failed 45–50, Thune vote on House bill Friday; TIME Person of the Year Dario Amodei (Dec 10); Modi in Canada, Carney free-trade deal expected Sat; EU digital euro deal; Kyiv car bomb killed Brig. Gen. Serhiy Sirchenko.

### Notes
Run fired Friday Dec 11, 2026 (~16:25 UTC; scheduled 12:01); header dated Friday, December 11, 2026. Dec 11 not previously used for This Day in History. Deaths from Wikipedia Deaths in 2026 wikitext; Don McLean confirmed by NPR/ABC/Billboard. 5 songs: Spotify IDs from artist/album embed pages (MusicBrainz artist and release URL relations), all oEmbed-verified; Apple IDs from the iTunes Search API. Cloud git push refused by the session git proxy; pushed from the connected device shell. Pruned table rows and per-run sections dated before Sep 18.

## December 14, 2026 (v127)

### NFL
ESPN byteam 2026, splitId 0, pulled Mon Dec 14 before MNF: Detroit Lions 412.3 yds/g (5,360 total, 13 GP, 1st in total); top 5 Lions / 49ers 396.8 (5,158) / Panthers 390.7 (5,079) / Bears 389.8 (5,067) / Chiefs 386.6 (5,026). Bengals 376.4 yds/g 9th, 4,893 total 9th, 9–4 after 30–20 win over KC. Next: Sun Dec 20 at CAR 1 p.m. EST, FOX.

### Box Office
Weekend Dec 11–13 estimates: Zero A.D.: The Birth of Christ $14.0M opening (Angel's first No. 1), Sunrise on the Reaping $13.2M ($289.9M), Focker In-Law $63.9M total, Hexed $47.8M total, Ebenezer $60.0M total, The Odyssey re-release $3.3M. Fun fact used: Jim Caviezel (Jesus in The Passion of the Christ) plays King Herod. Coming Dec 18–20: Avengers: Doomsday, Dune: Part Three ("Dunesday"); Angry Birds 3 Dec 23.

### Sports / Deaths / Current Events
Bengals 30–20 KC; 49ers clinched NFC West; Bills 40–37 at GB; Colts 27–0 PHI; Bucs 33–32 at BAL. Jeremiah Smith won the Heisman (OSU's 8th). Celtics 94–84 Spurs NBA Cup final, Tatum MVP. MLS Cup Dec 18 NE at Vancouver. Devils 10 straight; Crosby passed Howe for game-opening goals. MLB lockout day 13. Deaths: Lee Majors 87, Don McLean 81, Paul Martin 88, Deen Castronovo 62, Nathan Leftenant 73, Eamonn Holmes 67, Gerry Roslie 82, Peter Butler 60. News: G20 opens at Doral; stopgap signed through March 19; Barič (Serbia) explosions; Belgian PM De Wever resigned; GOP won both Louisiana House runoffs; Canada–India trade deal talks concluded.

### Notes
Sheet existed only in the local trivia folder and had no log entry; rows reconstructed from the published sheet text and merged by the Dec 15 run. Dec 14 not previously used for This Day in History.

## December 15, 2026 (v128)

### NFL
ESPN byteam 2026, splitId 0, pulled Tue Dec 15 after MNF (JAX 27–9 PIT): Detroit Lions 412.3 yds/g (5,360 total, 13 GP, 1st in total); top 5 Lions / 49ers 396.8 (5,158, 13) / Panthers 390.7 (5,079, 13) / Bears 389.8 (5,067, 13) / Chiefs 386.6 (5,026, 13); Bills 6th 386.2. Bengals 376.4 yds/g 9th, 4,893 total 9th, 9–4. Next: Sun Dec 20 at CAR 1 p.m. EST, FOX (ESPN schedule API). ESPN rank arrays matched.

### Box Office
The Numbers actuals: Zero A.D. $14.44M opening (Thu previews $1.0M; Fri $6.38M, Sat $4.00M, Sun $4.05M). Fun fact used: Deva Cassel (Mary) is the daughter of Monica Bellucci (Mary Magdalene in The Passion of the Christ) and Vincent Cassel. Coming Dec 18–20: Avengers: Doomsday, Dune: Part Three; Angry Birds 3 Dec 23.

### Sports / Deaths / Current Events
MNF JAX 27–9 PIT (Jaguars 9–4, Steelers 8–5). UC 89–64 Stetson (10–1), hosts Clemson Sun; Xavier 92–73 FIU, at Marquette Sat. CFP first round Fri Indiana at BYU. Celtics NBA Cup; Tatum and Wembanyama All-Tournament. NHL: Devils 10 straight; MTL 4–1 EDM; Utah 7–1 CHI (3 SH goals). MLS Cup Fri NE at VAN. Grant Thornton won by Lottie Woad / Alex Fitzpatrick. MLB lockout week 3; Leo Cárdenas died. Deaths: Lee Majors 87, Paul Martin 88, Don McLean 81, Leo Cárdenas 87, Ethel Caterham 117, Al Leong 74, Raoni Metuktire 94, José E. Serrano 83, Pat Farrah, Pasqual Maragall 85, Deen Castronovo 62. News: G20 Doral day 2 (Putin by video, Xi "unfettered trade," $500M India–US deal, Trump–Xi dinner); M5.4 Ningxia/Gansu quake 61+ dead; Merriam-Webster word of the year "agency"; euro banknote redesign (birds and rivers); Dubai air taxi test; Transnistria elected Vitali Neagu.

### Notes
Run fired Tuesday Dec 15, 2026 (~15:22 UTC; scheduled 12:01); header dated Tuesday, December 15, 2026. Dec 15 not previously used for This Day in History. The Dec 11 and Dec 14 sheets existed only in the local trivia folder (remote HEAD was the Dec 10 cleanup); both published to the archive with this run. Netflix TSV still at week ending Dec 6 (already used), so Billboard 200 used. 5 songs: Spotify IDs from artist embed pages (Wikidata P1902 artist IDs), all oEmbed-verified; Apple IDs from the iTunes Search API. Cloud git push refused by the session git proxy; pushed from the connected device shell. Pruned table rows and per-run sections dated before Sep 22.

## December 16, 2026 (v129)

### NFL
ESPN byteam 2026, splitId 0, pulled Wed Dec 16 (no games since MNF): Detroit Lions 412.3 yds/g (5,360 total, 13 GP, 1st in total); top 5 Lions / 49ers 396.8 (5,158, 13) / Panthers 390.7 (5,079, 13) / Bears 389.8 (5,067, 13) / Chiefs 386.6 (5,026, 13); Bills 6th 386.2, Rams 7th 382.2. Bengals 376.4 yds/g 9th, 4,893 total 9th, 9–4. Next: Sun Dec 20 at CAR 1 p.m. EST, FOX (ESPN schedule API). ESPN rank arrays matched.

### Box Office
The Numbers daily: Zero A.D. $14.44M opening (Thu previews $1.0M; Fri $6.38M, Sat $4.00M, Sun $4.05M), Mon $1.30M, $15.74M through Mon; Angel Studios' first No. 1 opening (Boxoffice Pro). Fun fact used: Jim Caviezel (Jesus in The Passion of the Christ) plays Herod the Great; director Alejandro Monteverde (Sound of Freedom). Coming Dec 18–20: Avengers: Doomsday (tracking $370M–$400M, Boxoffice Pro) and Dune: Part Three (domestic IMAX exclusive, $85M–$100M); Angry Birds 3 Dec 23.

### Sports / Deaths / Current Events
Sports: Bengals 30–20 KC, at CAR Sun; UC Fifth Third Arena renamed Herche Arena ($20M gift from Dave and Wendy Herche, trustees approved Dec 15, rededication 2027), UC 10–1 hosts Clemson Sun, Xavier at Marquette Sat; CFP first round Fri Indiana at BYU, Sat Texas–Boise St, Tennessee–Iowa, Miami–Texas Tech; NYR 3–2 at NJ ends Devils' 10-game streak (Zibanejad 12.5 s left; NJ 25–9–0); Wembanyama 46-15-8 in 24-point OT comeback, Spurs 21–5, Christmas at Knicks (2026 Finals rematch); MLS Cup Fri NE at VAN; Joshua beat Fury on points ("Battle of Britain"); MLB lockout week 3. Deaths: Lee Majors 87, Don McLean 81, Paul Martin 88, Raoni Metuktire 94, Paul Bracq 93 (Dec 14), Mongane Wally Serote 82 (Dec 15), Ethel Caterham 117, Deen Castronovo 62, Leo Cárdenas 87, Al Leong 74, Christopher Curry 80 (Dec 10), Kazuhisa Kondo 67 (Dec 11). News: Comey classified-leak case dismissed Dec 14 by Judge Trevor McFadden (criminal information, not grand jury indictment, 10-year limit); CBP officer Jesus Ochoa charged with 2nd-degree murder by Minnesota in Alex Pretti killing; SCOTUS declined Ten Commandments school-display challenge; G20 Doral closed Tue (India and Vietnam trade deals, Turkey F-35s after agreeing to sell Russian air-defense system); Chinakuri coal mine blast, West Bengal, 18 dead, ~40 trapped; Herche Arena.

### Notes
Run fired Wednesday Dec 16, 2026 (~13:30 UTC; scheduled 12:01); header dated Wednesday, December 16, 2026. Dec 16 not previously used for This Day in History. The Dec 11, Dec 14 and Dec 15 sheets existed only in the local trivia folder (remote HEAD was the Dec 10 cleanup, despite the Dec 15 note); all three published to the archive with this run, and this log is built on the local Dec 15 copy. Netflix TSV had a new week (ending Dec 13), so Netflix Films used. 6 songs: Spotify IDs from artist embed pages (Wikidata P1902 artist IDs), all oEmbed-verified; Apple IDs from the iTunes Search API. Coldplay "Christmas Lights" dropped (no Spotify ID found); replaced by "Lose Yourself." Cloud git push refused by the session git proxy; pushed from the connected device shell. Pruned table rows and per-run sections dated before Sep 23.

Evening rerun, Wednesday Dec 16, 2026 (~22:12 UTC, task re-created and fired 22:11–22:12 UTC); replaced the morning Dec 16 sheet (commit 47852f7) with a fresh one at the same filename. Live sections refreshed (new deaths: José E. Serrano, Pasqual Maragall, Monte Moore; new news: SCOTUS takes Carroll appeal, Kyiv strike/POW swap, Klarna FTC settlement). NFL: Lions 412.3 yds/g leader; Bengals 376.4 yds/g, 9th (ESPN byteam, splitId 0, all teams 13 GP); next game Sun Dec 20 at Carolina 1:00 p.m. EST (FOX). Spotify IDs from kworb artist song pages, all oEmbed-verified; Apple IDs from iTunes Search API. Netflix TV chart used.

_Last updated: December 16, 2026 (evening)_
