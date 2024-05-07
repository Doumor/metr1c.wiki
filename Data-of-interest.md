Информация о полном списке сессий и о топе сессий по потреблению (cpu-time-total, duration-all).
`./rac session list --cluster= --cluster-user= --cluster-pwd=`


Доступная производительность
`available-perfomance`

Среднее время обслуживания рабочим процессом одного клиентского обращения
`avg-call-time`

Среднее время, затрачиваемое рабочим процессом на обращения к серверу баз данных при выполнении одного клиентского обращения
`avg-db-call-time`

Среднее время обращения к менеджеру блокировок
`avg-lock-call-time`

Среднее время, затрачиваемое самим рабочим процессом на выполнение одного клиентского обращения
`avg-server-call-time`

<https://github.com/LazarenkoA/prometheus_1C_exporter/blob/master/explorers/AvailablePerformance.go>
`./rac process list --cluster= --cluster-user= --cluster-pwd=`


Добавить отображение типа используемой лицензии
`license-type` (Есть "soft", есть "HASP")


<https://github.com/LazarenkoA/prometheus_1C_exporter/blob/master/explorers/ExplorerClientLic.go>
`./rac session list --licenses --cluster= --cluster-user= --cluster-pwd=`


Добавить разбивку по хосту (отображать дополнительно общее количество с уникальными хостами). Нужно для выявления, когда 1С запускает один пользователь много раз, потребляя чрезмерное количество лицензий. Важно учесть, что запуски в веб версии не отображают имя хоста => каждый их запуск должен считаться "уникальным".

<https://github.com/LazarenkoA/prometheus_1C_exporter/blob/master/explorers/Sessions.go>
`./rac session list --cluster= --cluster-user= --cluster-pwd=`


Проверка галки "блокировка регламентных заданий"
(Должно быть в ./rac cluster). Вывод в prometheus информации об этой галке. Если она стоит, то это значит, что сейчас идут работы на сервере 1С.

+

APDEX через расширение.

APDEX любят 1Сники. Это показатель для каждой операции (например, проводка какого-то документа), который показывает насколько быстро проходит операция соответственно требованиям по времени. Только это если и потребуется, то вряд ли скоро, потому что чтобы просто сформировать этот список операций нужно спрашивать пользователей. Чаще применяется в базах, связанных с торговлей, где попросту операции и скорость важны.

`https://github.com/ValentinKozlov/1C_PrometheusExporter`