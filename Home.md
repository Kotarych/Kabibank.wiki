Kabibank - плагин на банк который в качестве валюты использует предметы из майкрафт, доступно больше одной валюты, переводы доступные на банковские карты с другими валютамы.
Банкоматы открываются при клике на любой блок на который вы поставите точку у каждого банкомата есть свое хранилище валют при клике на банкомат открывается удобное меню для пополнение снятие и перевода денег.
Добавление валюты:
В нашем примере название валюты будет Diamond, а материал валюты DIAMOND.
1) Добавьте его в список currencyList в config.yml, любое имя
currencyList: 
 - Diamond
2) Присвойте его объекту materialDiamond, materia + название валюты
materialDiamond: 'DIAMOND'
3) Если есть более 1 валюты, установите ее обменный курс, чтобы иметь возможность переводить из одной валюты в другую, exchangeRateDiamondToGold, exchangeRate + валюта, которая больше + To + валюта, которая меньше
exchangeRateDiamondToGold: 30 в данном примере 1 алмаз = 30 золота

Команды плагина:
/kabibank reload - перезагрузить конфигурацию
/bank create - создание банкомата на вашем местенахождение
/bank create <y> <x> <z> - создать банкомата на позначеных координатах
/bank delete <number> - удалить банкомат без возврата валюты с банкомата (удаление через меню что бы получить валюту)
/bank list - список банкоматов
/bank help - меню помощи

Права плагина:
Kabibank.reload - право на перезаргузку плагина
Kabibank.createBank - создание банкомата
Kabibank.listBank - списко банкоматов
Kabibank.deleteBank - удаление банкомата
Kabibank.helpBank - меню помощи команды Bank

Kabibank.mainMenu - право на открытия главного меню
Kabibank.personnel - право на просмотр меню персонала
Kabibank.createCard - право на создание карты
Kabibank.menuCard - право на открытия меню мои карты
Kabibank.transferMoney - право на перевод денег другим игрокам

Kabibank is a banking plugin that uses Mycraft items as currency, more than one currency is available and transfers to bank cards with other currencies.
ATMs are opened by clicking on the block you specified when creating the ATM. Each ATM has its own currency vault, and clicking on an ATM opens a handy menu for deposits, withdrawals and transfers, as well as other features.
Adding a currency:
In our example the currency name would be Diamond and the currency material would be DIAMOND.
1) Add it to the currencyList in config.yml, any name
currencyList: 
 - Diamond.
2) Assign this to the materialDiamond object, materia + currency name
materialDiamond: 'DIAMOND'
3) If more than 1 currency exists, set its exchange rate to be able to translate from one currency to another, exchangeRateDiamondToGold, exchangeRate + currency that is bigger + To + currency that is smaller
exchangeRateDiamondToGold: 30 in this example 1 diamond = 30 gold

Plugin commands:
/kabibank reload - reload the configuration
/bank create - create ATM in your location
/bank create <y> <x> <z> - create ATM using given coordinates
/bank delete <number> - delete ATM without returning the currency from the ATM (delete through menu to get currency)
/bank list - list of ATMs
/bank help - help menu

Permission for plugin:
Kabibank.reload - right to reload the plugin
Kabibank.createBank - creation of ATM
Kabibank.listBank - list of ATMs
Kabibank.deleteBank - deletion of ATM
Kabibank.helpBank - help menu

Kabibank.mainMenu - right to open the main menu
Kabibank.personnel - right to view the personnel menu
Kabibank.createCard - right to create a card
Kabibank.menuCard - right to open the bankcard menu
Kabibank.transferMoney - right to transfer money to other players
