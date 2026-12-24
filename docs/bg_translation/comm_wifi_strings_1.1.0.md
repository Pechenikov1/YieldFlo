# Comm / WiFi setup texts (YieldFlo 1.1.0) – proposed keys and Bulgarian translation

In 1.1.0 these user-visible texts are hard-coded in English in `frmMenu.Designer.cs`, `frmMenuComm.*`, `frmWifiSetup.cs`, `clsModuleOffer.cs`, `clsTabletHotspot.cs` and `clsWifiSetup.cs`. Messages that are built from pieces in the code are written here as whole sentences with `{0}`/`{1}`, so they can go into `Lang.resx` and be formatted with `string.Format`.

Key names are only suggestions. Ready-to-paste fragments: [`Lang.resx.fragment.xml`](Lang.resx.fragment.xml) and [`Lang.bg.resx.fragment.xml`](Lang.bg.resx.fragment.xml).

> The module web portal itself is left in English on purpose: `clsWifiSetup` reads the portal page and looks for "Password refused" and "Connected to".

| # | Suggested key | English | Bulgarian | Used in |
|---|---|---|---|---|
| 1 | `lgCommButton` | Comm | Комуникация | frmMenu.Designer – btnComm |
| 2 | `lgEnabled` | Enabled | Включено | frmMenuComm.Designer – ckWifi, ckCan |
| 3 | `lgModuleStatusNone` | Module: -- | Модул: -- | frmMenuComm.Designer – lblModuleIP, lblCanModule |
| 4 | `lgModuleNotInUse` | Module: Not in use | Модул: не се използва | frmMenuComm.cs |
| 5 | `lgModuleConnected` | Module: Connected{0} | Модул: свързан{0} | frmMenuComm.cs ({0} = IP suffix) |
| 6 | `lgModuleNotConnected` | Module: Not Connected{0} | Модул: не е свързан{0} | frmMenuComm.cs |
| 7 | `lgWifiInfoComm` | Connect the PC to the module's access point, a WiFi network, or wired Ethernet (W5500). The module's own page is at http://192.168.200.1 on its access point. | Свържете компютъра към точката за достъп на модула, към WiFi мрежа или чрез кабелен Ethernet (W5500). Страницата на модула е на http://192.168.200.1 през неговата точка за достъп. | frmMenuComm.Designer – lblWifiInfo |
| 8 | `lgSetUpModuleWifi` | Set Up Module WiFi | Настрой WiFi на модула | frmMenuComm.Designer – btnWifiSetup |
| 9 | `lgTabletHotspot` | Tablet Hotspot | Точка за достъп на таблета | frmMenuComm.Designer/cs, clsModuleOffer, clsTabletHotspot (dialog title) |
| 10 | `lgHotspotNone` | Hotspot: -- | Точка за достъп: -- | frmMenuComm |
| 11 | `lgHotspotWorking` | Hotspot: working... | Точка за достъп: изчакване... | frmMenuComm |
| 12 | `lgHotspotStarting` | Hotspot: starting... | Точка за достъп: стартира... | frmMenuComm |
| 13 | `lgHotspotOn` | Hotspot: On  {0} | Точка за достъп: вкл.  {0} | frmMenuComm ({0} = SSID) |
| 14 | `lgHotspotOff` | Hotspot: Off | Точка за достъп: изкл. | frmMenuComm |
| 15 | `lgHotspotRetrying` | , retrying | , нов опит | frmMenuComm |
| 16 | `lgHotspotNot24` |   (not 2.4 GHz, module can't join) |   (не е 2,4 GHz, модулът не може да се свърже) | frmMenuComm |
| 17 | `lgHotspotFirewall` |   (firewall is blocking module data, press Save to allow it) |   (защитната стена блокира данните от модула – натиснете „Запази“, за да ги разрешите) | frmMenuComm |
| 18 | `lgHotspotBand5` | Hotspot: {0}.  This PC is on {1} at 5 GHz. Set the PC's WiFi to 2.4 GHz (see Help). | Точка за достъп: {0}.  Компютърът е на {1} на 5 GHz. Превключете WiFi на компютъра на 2,4 GHz (вижте Помощ). | frmMenuComm |
| 19 | `lgOpenBrowserFailed` | Could not open the browser: {0} | Браузърът не можа да се отвори: {0} | frmMenuComm |
| 20 | `lgModulePage` | Module Page | Страница на модула | frmMenuComm (dialog title) |
| 21 | `lgModuleOfferPrompt` | A module is in range but not sending data:  {0}<br><br>Set up its WiFi now? It takes about a minute. | Има модул в обхват, но не изпраща данни:  {0}<br><br>Да се настрои ли сега неговият WiFi? Отнема около минута. | clsModuleOffer |
| 22 | `lgModuleWifiSetup` | Module WiFi Setup | Настройка на WiFi на модула | clsModuleOffer, frmWifiSetup (title) |
| 23 | `lgFirewallPrompt` | Windows Firewall is blocking module data from the tablet hotspot.<br><br>Allow it now? Windows will ask for permission. | Защитната стена на Windows блокира данните от модула през точката за достъп на таблета.<br><br>Да се разрешат ли сега? Windows ще поиска разрешение. | clsTabletHotspot |
| 24 | `lgBand5Help` | This PC is connected to {0} on 5 GHz, so the module may not be able to join the tablet hotspot.<br><br>Set this PC's WiFi to use 2.4 GHz:<br>1. Press Windows+R, type ncpa.cpl and press Enter.<br>2. Right-click Wi-Fi and choose Properties, then Configure, then the Advanced tab.<br>3. Set Preferred Band to Prefer 2.4GHz band. On some PCs it is called Band or Wireless Mode.<br>4. Press OK and wait for the PC to reconnect to {0}.<br><br>Or set {0} itself to 2.4 GHz, if the phone or router has that setting. | Компютърът е свързан към {0} на 5 GHz, затова модулът може да не успее да се свърже към точката за достъп на таблета.<br><br>Настройте WiFi на компютъра да използва 2,4 GHz:<br>1. Натиснете Windows+R, въведете ncpa.cpl и натиснете Enter.<br>2. Щракнете с десния бутон върху Wi-Fi и изберете Properties (Свойства), след това Configure (Конфигуриране) и раздела Advanced (Разширени).<br>3. Задайте Preferred Band на Prefer 2.4GHz band. На някои компютри настройката се казва Band или Wireless Mode.<br>4. Натиснете OK и изчакайте компютърът да се свърже отново към {0}.<br><br>Или превключете самата {0} на 2,4 GHz, ако телефонът или рутерът има такава настройка. | clsTabletHotspot |
| 25 | `lgHotspotDefaultName` | YieldFlo hotspot | Точка за достъп YieldFlo | clsTabletHotspot (only if shown to the user) |
| 26 | `lgNetworkPassword` | Network password | Парола на мрежата | frmWifiSetup |
| 27 | `lgHotspotPassword` | Hotspot password | Парола на точката за достъп | frmWifiSetup |
| 28 | `lgLocked` |    locked |    заключена | frmWifiSetup (network list) |
| 29 | `lgNoWifiAdapter` | No WiFi adapter found on this PC. | На този компютър не е открит WiFi адаптер. | frmWifiSetup |
| 30 | `lgPcNotOnWifi` | This PC is not on a WiFi network. Connect to the network the module should use, then reopen this page. | Компютърът не е свързан към WiFi мрежа. Свържете се към мрежата, която модулът трябва да използва, и отворете тази страница отново. | frmWifiSetup |
| 31 | `lgNetworkForModule` | Network for the module:  {0}   (channel {1}) | Мрежа за модула:  {0}   (канал {1}) | frmWifiSetup |
| 32 | `lgNetworkForModuleHotspot` | Network for the module:  {0}   (tablet hotspot) | Мрежа за модула:  {0}   (точка за достъп на таблета) | frmWifiSetup |
| 33 | `lgReadingHotspot` | Reading the tablet hotspot ... | Четене на точката за достъп на таблета ... | frmWifiSetup |
| 34 | `lgReadHotspotFailed` | Could not read the tablet hotspot. Check it on the Comm page. | Точката за достъп на таблета не можа да бъде прочетена. Проверете я на страницата „Комуникация“. | frmWifiSetup |
| 35 | `lgScanning` | Scanning ... | Търсене ... | frmWifiSetup |
| 36 | `lgNoModulesFound` | No modules found — is the module powered up? | Не са открити модули — захранен ли е модулът? | frmWifiSetup |
| 37 | `lgSelectModuleFirst` | Select a module first. | Първо изберете модул. | frmWifiSetup |
| 38 | `lgHotspotNotRead` | The tablet hotspot could not be read. | Точката за достъп на таблета не можа да бъде прочетена. | frmWifiSetup |
| 39 | `lgEnterPasswordFor` | Enter the password for {0}. | Въведете паролата за {0}. | frmWifiSetup |
| 40 | `lgPasswordTooLong` | That password is longer than 63 characters, which is more than the module can store. | Паролата е по-дълга от 63 знака – повече, отколкото модулът може да запази. | frmWifiSetup |
| 41 | `lgSsidTooLong` | That network name is longer than 32 characters, which is more than the module can store. | Името на мрежата е по-дълго от 32 знака – повече, отколкото модулът може да запази. | frmWifiSetup |
| 42 | `lgJobRecordingNoWifi` | A job is recording. Stop recording before setting up WiFi. | Задача записва. Спрете записа, преди да настройвате WiFi. | frmWifiSetup |
| 43 | `lgSendHotspotPrompt` | Send the tablet hotspot's details to {0}?<br><br>Module data stops for about a minute. | Да се изпратят ли данните на точката за достъп на таблета към {0}?<br><br>Данните от модула спират за около минута. | frmWifiSetup |
| 44 | `lgSendHotspotPromptUplink` | Send the tablet hotspot's details to {0}?<br><br>Module data stops for about a minute, and so does anything using {1}, including GPS corrections. | Да се изпратят ли данните на точката за достъп на таблета към {0}?<br><br>Данните от модула спират за около минута, както и всичко, което използва {1}, включително GPS корекциите. | frmWifiSetup |
| 45 | `lgSendNetworkPrompt` | Send the details of {0} to {1}?<br><br>This PC leaves {0} for about a minute, so anything using that network — including GPS corrections — stops until it is back. | Да се изпратят ли данните на {0} към {1}?<br><br>Компютърът напуска {0} за около минута, затова всичко, което използва тази мрежа — включително GPS корекциите — спира, докато се върне. | frmWifiSetup |
| 46 | `lgChangesToWifi` | If the module is on CAN or Ethernet, it changes to WiFi. | Ако модулът е на CAN или Ethernet, той се превключва на WiFi. | frmWifiSetup |
| 47 | `lgModuleOnNetwork` | The module is on {0} and sending data. | Модулът е в {0} и изпраща данни. | frmWifiSetup |
| 48 | `lgPasswordRefusedBy` | {0} refused the password.<br><br>Check it and try again. The module keeps trying in the background. | {0} отхвърли паролата.<br><br>Проверете я и опитайте отново. Модулът продължава да опитва във фонов режим. | frmWifiSetup |
| 49 | `lgModuleHotspotFailed` | Could not get onto the module's hotspot.<br><br>{0}<br><br>If the hotspot has a password, enter it above. | Не можа да се осъществи връзка с точката за достъп на модула.<br><br>{0}<br><br>Ако точката за достъп има парола, въведете я по-горе. | frmWifiSetup |
| 50 | `lgSetupIncomplete` | Setup did not complete. See the log. | Настройката не завърши. Вижте дневника. | frmWifiSetup |
| 51 | `lgCancelling` | Cancelling ... | Отказване ... | frmWifiSetup |
| 52 | `lgCancellingHotspot` | Cancelling — turning the tablet hotspot back on if needed ... | Отказване — точката за достъп на таблета се включва отново, ако е нужно ... | frmWifiSetup |
| 53 | `lgCancellingRejoin` | Cancelling — putting this PC back on {0} if needed ... | Отказване — компютърът се връща в {0}, ако е нужно ... | frmWifiSetup |
| 54 | `lgCancelledNoRejoin` | Cancelled, but this PC could not get back onto {0}. | Отказано, но компютърът не успя да се върне в {0}. | clsWifiSetup |
| 55 | `lgJoining` | Joining {0} ... | Свързване към {0} ... | clsWifiSetup (log) |
| 56 | `lgJoinHotspotFailed` | Could not join the hotspot: {0} | Неуспешно свързване към точката за достъп: {0} | clsWifiSetup |
| 57 | `lgNoDhcp` | Joined, but the hotspot handed out no address. | Свързан, но точката за достъп не даде IP адрес. | clsWifiSetup |
| 58 | `lgSendingCredentials` | Sending network name and password ... | Изпращане на името и паролата на мрежата ... | clsWifiSetup (log) |
| 59 | `lgModulePageNoAnswer` | The module's settings page did not answer: {0} | Страницата с настройки на модула не отговори: {0} | clsWifiSetup |
| 60 | `lgHotspotNotBack` | The module has the details, but the tablet hotspot did not come back on. Check it on the Comm page; the module joins once it is on. | Модулът има данните, но точката за достъп на таблета не се включи отново. Проверете я на страницата „Комуникация“; модулът ще се свърже, щом тя се включи. | clsWifiSetup |
| 61 | `lgWaitingForModule` | Waiting up to {0} s for the module on {1} ... | Изчакване до {0} сек. за модула в {1} ... | clsWifiSetup (log) |
| 62 | `lgNothingArrived` | Nothing arrived. Asking the module why ... | Не пристигнаха данни. Модулът се пита защо ... | clsWifiSetup (log) |
| 63 | `lgModuleRetryAsked` | Asked the module to try again. Waiting up to {0} s ... | Поискан е нов опит от модула. Изчакване до {0} сек. ... | clsWifiSetup (log) |
| 64 | `lgSetupComplete` | Module is sending data. Setup complete. | Модулът изпраща данни. Настройката е завършена. | clsWifiSetup (log) |
| 65 | `lgReconnectingPc` | Reconnecting this PC to {0} ... | Компютърът се свързва отново към {0} ... | clsWifiSetup (log) |
| 66 | `lgTurningHotspotOn` | Turning the tablet hotspot back on ... | Точката за достъп на таблета се включва отново ... | clsWifiSetup (log) |
| 67 | `lgNoPacketsHelp` | The module joined {0} but its data is not reaching the PC. Check the Windows Firewall rule for UDP 30100 on this network, and whether the access point blocks traffic between clients. | Модулът се свърза към {0}, но данните му не стигат до компютъра. Проверете правилото на защитната стена на Windows за UDP 30100 в тази мрежа и дали точката за достъп блокира трафика между клиентите. | clsWifiSetup |
| 68 | `lgNotJoinedHelp` | The module has the credentials but has not joined {0}.<br><br>The module uses one radio for its own hotspot and for finding the network, so it searches slowly while anything is connected to its hotspot. Stay off the module's hotspot and give it a minute.<br><br>Otherwise check the password, and that the network is in range of the module. A network with no 2.4 GHz band cannot be joined at all. | Модулът има данните за достъп, но не се е свързал към {0}.<br><br>Модулът използва едно радио и за собствената си точка за достъп, и за търсене на мрежата, затова търси бавно, докато нещо е свързано към точката му за достъп. Не се свързвайте към точката за достъп на модула и изчакайте минута.<br><br>Иначе проверете паролата и дали мрежата е в обхвата на модула. Към мрежа без лента 2,4 GHz модулът изобщо не може да се свърже. | clsWifiSetup |
