# HorseFeeder
Krmič koní, využívá seno na zemi nebo v batohu postavy. Vodu napájí ze žlabů nebo sudu.


# Sbírání pole
Makro má dva režimy, známé pole a obyčejné sbírání.

Sbírá rostliny, pokud vznikne hlína, zasadí tu samou rostlinu, která tam rostla, jinak nechá místo prázdné.

Lze využít RailEditor pro správu kolejí makra, viz obrázek.
V tomto případě makro automaticky rozpozná pole a celé ho zpracuje.

![image](https://user-images.githubusercontent.com/17796499/156773011-be5e86f5-ca2f-4f45-8ea9-43e05f9f29e7.png)

## Paměť
Koleje s názvem _Pamet_ se používají pro rozpoznání pole. 

Do těchto kolejí zapíšu jednu souřadnici, nejčastěji hned za brankou pole, a do poznámku napíšu **název kolejí**, které se mají na tomto poli použít, viz obrázek
![image](https://user-images.githubusercontent.com/17796499/156773037-7cab5aee-be43-44ca-af33-342aae5db250.png)

# RailEditor
Nástroj pro editování kolejí pro makra.
Kód zkopírujte jako normální makro, výchozí umístění pro soubory XAML je složka _\Data\Plugins\ClassicAssist\WPF_, ale můžete je dát kamkoliv, stačí ve skriptu změnit cestu.

# Cooldown
Gump pro zobrazení vlastních cooldownů

![AndariaUO_Q2JFtiQ0pj](https://user-images.githubusercontent.com/17796499/190083719-d479d366-4d27-49a9-bbee-f49e72f1cd22.gif)

Použití:

Makro Cooldown musí být nastaveno na _Spustit na pozadí_

Zavolání funkce AddCooldown("Drtivák", 20)
