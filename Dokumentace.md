# Projekt_MPS Jan Říha

Dobrý den, 

představuju vám můj pololetní projekt, 

Cíl : Chtěl jsem vytvořit napodobeninu hry Level Devil (https://playleveldevil.com/) ve hře Geometry Dash.
GD = Geometry Dash

GD je hra kde hráč skáče do rytmu a snaží se neumřít, ale hráči našli několik způsobů jak ze hry udělat prostředí pro logické programy a vlastně cokoli.
V GD se nekóduje jako v nějakém jazyce, v GD se vytváří levely pomocí objektů a triggerů, trigger je něco jako řádek kódu, a každý trigger dělá něco jiného, třeba move trigger asi uhádnete co dělá, trigger má nějakou hodnotu (Group ID) a aby trigger fungoval, objekt musí také mít totožný Group ID (*viz Priklad.png*).

Takhle pro srovnání vypadá klasický level v GD : (https://www.youtube.com/watch?v=E5L083YQzVE)
Takhle vypadá level, na kterém někdo strávil stovky hodin : (https://www.youtube.com/watch?v=UKqMBAxxun8)

Postup : Nejprve jsem vytvořil funkční animaci postavičky (https://www.youtube.com/watch?v=dFSlPZ8rrpQ), pokračoval jsou tvorbou prvního levelu, následně jsem vytvořil funkční menu na přepínání mezi levely a světy 
(*viz. Menu.png*), pak jsem dostal super nápad vytvořit animaci na začátku levelu, a pak jsem udělal přechod mezi levlem a menu. Celý layout levelu vypadá nějak takto : (*viz. Layout.png*). Level obsahuje hodně grafických prostředků což není moje silná stránka, ale zkusil jsem udělat level celkově a animace alespoň trochu pěkné :) .

Problémy a řešení: Hodně potíži jsem musel řešit, když jsem si nevšiml a nějakému objektu jsem nedal Group ID, nebo naopak že jsem triggeru nedal hodnotu, u tvorby animace mi dělalo velký problém zjisit, jak docílit, aby když jsem byl ve vzduchu a dopadl jsem, aby zmizela postavička stání, několik pokusů mi trvalo než jsem zjistil jak to vyřešit.

Video s kompletním vysvětlením funkčnosti : (https://youtu.be/84yK-hp-vKo)

Statistiky: Celý level obsahuje 14 609 objektů. 
            Na tvorbě jsem strávil přibližně 35 hodin, přičemž tak polovinu na animacích a grafice. 
            Počet triggerů je cca 250. 

Citace: Rád bych poděkoval tvůrci originální hry Level Devil, jinak celý projekt jsem udělal sám a bez použití AI :)
            
Po vánocích vám rád donesu hru dát zahrát :)


