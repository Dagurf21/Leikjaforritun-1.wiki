### [Allar C# skrár](https://github.com/Dagurf21/Leikjaforritun-1/tree/main/Verkefni%202)
### [Myndband af leiknum](https://youtu.be/kTyi_ey5TIc)
### [Release af leik](https://github.com/Dagurf21/Leikjaforritun-1/releases/tag/Leikur)
# Coin Quest - leikur
### Leikurinn byggir á því að þú reynir að ná í 7 peninga í hverju borði. 
1. Fyrsta borðið er frekar einfalt þar sem þú þarft bara að hoppa á milli "Platforma" og ná í peningana,
1. Annað borðið er töluvert erfiðara, þar sem þú þarft núna að komast frfam hjá kössum sem eru kyrrstæðir, eða hreyfast upp og niður eða hægri vinstri. Þegar Græna peningnum er náð vinnur þú leikinn.
## Í þessum leik uppfyllti ég eftirfaranadi skilyrði.
1. Það eru 2 borð en 4 scenes, þar sem ég notaði 2 auka scene fyrir Menu og gameover
1. Leikmaðurinn minn er rauður kubbur
1. Notaðir eru örva takkarnir til að hreyfa sig í allar áttir, einnig er hægt að snúa sér með "f" og "g". Og síðan er hoppað með "SpaceBar"
1. Það eru margar hindranir í leiknum en eru þær bara í seinna borðinu, Það eru 3 tegundir og heita þær "BombStill", "BombUpDown" og "BombSideToSide". Allar "bombur" eru með 2 script, allar með "BombController" en síðan er sér Script sem sér um að hreyfa þau annað hvort til hliðar eða upp og niður.
1. Allir Gullpeningar eru prefab og notast við 2 script, bæði "CoinController" og einnig "GameControllerLeikur"
1. Öll paltform, coins, bombur er allt prefabs.
1. Það er Main Menu scene þegar leikurinn er ræstur
1. UI Elementið hjá mér var peningafjöldi.
1. Þegar leikmaður snertir pening hækkar hann um +1 en lækkar um -1 þegar hann snertir sprengju.
1. Game Over scene kemur ef leikmaður fer lægra en 0 í peninga fjölda.
1. Möppur eru allar vel skipulagðar og með skýrandi nöfnum.