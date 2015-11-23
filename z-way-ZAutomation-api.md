
* Засылаем POST на http://z-way-server-ip:8083/ZAutomation/api/v1/login с JSON {'login':'admin','password':'admin'}
* В ответ получаем JSON с токеном {'sid' : 'bla-bla-bla'}
* В последующих запросах указываем его в хидерах или кукой. С хидерами пока не разобрался, передаю куку {'Cookie':   'ZWAYSession=bla-bla-bla'}
*Получаем список устройств с помощью GET к /ZAutomation/api/v1/devices
* Раз в две секунды дергаем /ZAutomation/api/v1/devices?since=Юникстаймстемп - 2 секунды
* Если в ответе поле structureChanged === true, значит поменялся список устройств.