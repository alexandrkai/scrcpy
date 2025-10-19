Для просмотра серийного номера телефона надо набрать *#06#

C:\Windows\System32>adb devices -l
List of devices attached
264af873               device product:vayu_global model:M2102J20SG device:vayu transport_id:15
5DUOSST8XG45GMMR       device product:rodin_global model:2412DPC0AG device:rodin transport_id:14

Подключение через usb 
scrcpy --serial 264af873
scrcpy --serial 5DUOSST8XG45GMMR

подключение 2 телефонов к компьютеру через WIFI(все они телефоны+компютер должны быть подключены к одному и тому же WIFI)
1. скачиваем ПО https://scrcpy.org/download/ и размещаем в какой-нибудь папке компьютера. Прописываем эту папку в PATH

2. Подключаем телефон 1 через USB к компьютеру. Смотрим к какой сети WIFI подключен телефон и какой адрес ему дали
подключаем телефон к порту компьютера
adb -d tcpip 5555
adb connect <IP адрес телефона в WIFI>
для получения серийного номера телефона 
adb devices -l
определяем его <серийный номер>
отключаем телефон от USB
подключаемся к телефону
scrcpy -s <IP адрес телефона в WIFI>

ы. Подключаем телефон 2 через USB к компьютеру. Смотрим к какой сети WIFI подключен телефон и какой  <IP адрес телефона в WIFI> ему дали
подключаем телефон к порту компьютера
adb -d tcpip 5554
adb connect <IP адрес телефона в WIFI>
для получения серийного номера телефона 
adb devices -l
определяем его <серийный номер>
отключаем телефон от USB
подключаемся к телефону
scrcpy -s <IP адрес телефона в WIFI>