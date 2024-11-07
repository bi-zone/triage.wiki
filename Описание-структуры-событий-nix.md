# Profiles, типы и примеры событий
Описание | Profile | Event Type | JSON файл с примером
-- | -- | -- | -- 
Инвентаризация общего состояния системы | hostinfo | [HostInfo](#hostinfo) | [EndpointState.json](https://github.com/bi-zone/triage/tree/main/nix/event-examples/hostinfo/EndpointState.json)
Инвентаризация процессов | processes | [ProcessInfo](#ProcessInfo) | [ProcessFound.json](https://github.com/bi-zone/triage/tree/main/nix/event-examples/processes/ProcessFound.json)
Инвентаризация автозагрузки | autoruns | [AsepInfo](#asepinfo) | [AutorunBashEntryFound.json](https://github.com/bi-zone/triage/tree/main/nix/event-examples/autoruns/AutorunBashEntryFound.json)<br/> [AutorunCronEntryFound.json](https://github.com/bi-zone/triage/tree/main/nix/event-examples/autoruns/AutorunCronEntryFound.json)<br/> [AutorunKernelModuleFound.json](https://github.com/bi-zone/triage/tree/main/nix/event-examples/autoruns/AutorunKernelModuleFound.json)<br/> [AutorunSystemdTimerFound.json](https://github.com/bi-zone/triage/tree/main/nix/event-examples/autoruns/AutorunSystemdTimerFound.json)<br/> [AutorunSystemdServiceFound.json](https://github.com/bi-zone/triage/tree/main/nix/event-examples/autoruns/AutorunSystemdServiceFound.json)
Инвентаризация сетевых подключений | netconn | [NetworkConnectionInfo](#NetworkConnectionInfo) | [NetworkConnectionFound.json](https://github.com/bi-zone/triage/tree/main/nix/event-examples/netconn/NetworkConnectionFound.json)
| | | [NetworkPortOpenInfo](#NetworkPortOpenInfo) | [NetworkOpenPortFound.json](https://github.com/bi-zone/triage/tree/main/nix/event-examples/netconn/NetworkOpenPortFound.json)
Инвентаризация пользовательских сессий | sessions | [LogonInfo](#LogonInfo) | [UserLogonFound.json](https://github.com/bi-zone/triage/tree/main/nix/event-examples/sessions/UserLogonFound.json)
Инвентаризация сетевой конфигурации системы | networks | [NetworkHostsFileInfo](#NetworkHostsFileInfo) | - 
| | | [NetworkDNSInfo](#NetworkDNSInfo) | - 
| | | [FWRuleInfo](#FWRuleInfo) | -
| | | [NetworkARPInfo](#NetworkARPInfo) | - 
| | | [NetworkRouteInfo](#NetworkRouteInfo) | - 
| | | [NetworkInterfaceInfo](#NetworkInterfaceInfo) | [NetworkInterfaceFound.json](https://github.com/bi-zone/triage/tree/main/nix/event-examples/networks/NetworkInterfaceFound.json)
| | | [FileLineInfo](#FileLineInfo) | [LineInFileFound.json](https://github.com/bi-zone/triage/tree/main/nix/event-examples/networks/LineInFileFound.json)
| | | [CommandOutput](#CommandOutput) | [CommandOutput.json](https://github.com/bi-zone/triage/tree/main/nix/event-examples/networks/CommandOutput.json)
Инвентаризация смонтированных носителей | mounts | [FileLineInfo](#FileLineInfo) | - 
| | | [MountInfo](#MountInfo) | [MountedFsFound.json](https://github.com/bi-zone/triage/tree/main/nix/event-examples/mounts/MountedFsFound.json)
Инвентаризация пользователей и групп | users | [LogonOutgoingHistory](#LogonOutgoingHistory) | -
| | | [GroupInfo](#GroupInfo) | - 
| | | [UserInfo](#UserInfo) | [UserFound.json](https://github.com/bi-zone/triage/tree/main/nix/event-examples/users/UserFound.json)
| | | [SSHKeyInfo](#SSHKeyInfo) | [SSHAuthorizedKeyFound.json](https://github.com/bi-zone/triage/tree/main/nix/event-examples/users/SSHAuthorizedKeyFound.json)
| | | [SudoersInfo](#SudoersInfo) | [SudoersEntryFound.json](https://github.com/bi-zone/triage/tree/main/nix/event-examples/users/SudoersEntryFound.json)
| | | [FileLineInfo](#FileLineInfo) | [LineInFileFound.json](https://github.com/bi-zone/triage/tree/main/nix/event-examples/users/LineInFileFound.json)
Инвентаризация контейнеров | containers | [CommandOutput](#CommandOutput) | [CommandOutput.json](https://github.com/bi-zone/triage/tree/main/nix/event-examples/containers/CommandOutput.json)
| | | [K8SPodInfo](#K8SPodInfo) | -
| | | [ContainerRuntimeInfo](#ContainerRuntimeInfo) | -
| | | [ContainerImageInfo](#ContainerImageInfo) | -
| | | [ContainerInfo](#ContainerInfo) | - 
Инвентаризация истории входов | logonhist | [LogonHistorySuccess](#LogonHistorySuccess) | [UserLogonHistoryFound.json](https://github.com/bi-zone/triage/tree/main/nix/event-examples/logonhist/UserLogonHistoryFound.json)
| | | [LogonHistoryFailure](#LogonHistoryFailure) | [UserLogonFailHistoryFound.json](https://github.com/bi-zone/triage/tree/main/nix/event-examples/logonhist/UserLogonFailHistoryFound.json)
Инвентаризация истории команд | commandhist | [ConsoleCommandInfo](#ConsoleCommandInfo) | [CommandHistoryFound.json](https://github.com/bi-zone/triage/tree/main/nix/event-examples/cmdhist/CommandHistoryFound.json)
Инвентаризация программного обеспечения | packages | [AppRepoInfo](#AppRepoInfo) | -
| | | [FileCorruptInfo](#FileCorruptInfo) | -
| | | [CommandOutput](#CommandOutput) | [CommandOutput.json](https://github.com/bi-zone/triage/tree/main/nix/event-examples/packages/CommandOutput.json)
| | | [AppInfo](#AppInfo) | [PackageFound.json](https://github.com/bi-zone/triage/tree/main/nix/event-examples/packages/PackageFound.json)
| | | [FileLineInfo](#FileLineInfo) | [LineInFileFound.json](https://github.com/bi-zone/triage/tree/main/nix/event-examples/packages/LineInFileFound.json)
Инвентаризация каталогов файловой системы | keydirsinfo | [FileInfo](#FileInfo) | [FileFound.json](https://github.com/bi-zone/triage/tree/main/nix/event-examples/keydirsinfo/FileFound.json)
Инвентаризация общих каталогов (SMB, NFS) | shares | [ShareInfo](#ShareInfo) | -
Инвентаризация открытых файлов | openfiles | [FileOpenInfo](#FileOpenInfo) | [CommandOutput.json](https://github.com/bi-zone/triage/tree/main/nix/event-examples/openfiles/CommandOutput.json)

> При сохранении результатов работы BI.ZONE Triage выводится ряд служебных полей, не описанных в модели данных: Action, EventGUID, EventID, EventRuleName, EventRulesVersion, EventTime, ServiceVersion, SystemAgentID, SystemHostname, SystemOSName, SystemOSType.

<p><ac:structured-macro ac:name="toc" ac:schema-version="1" ac:macro-id="02414faa-2256-4139-9eb6-540d89eea9f3" /></p>
<hr />
<h1>Общие наборы полей</h1>
<p>В данном разделе содержится описание общих наборов полей, переиспользуемых в различных событиях.</p>
<h2>EventFields</h2>
<p>Набор полей, описывающих служебные атрибуты события - тип, ID, время и т.п.</p>
<table class="fixed-width wrapped" style="width: 80.2185%;"><colgroup><col style="width: 14.826%;" /><col style="width: 8.85023%;" /><col style="width: 33.3586%;" /><col style="width: 42.9652%;" /></colgroup>
<tbody>
<tr>
<th style="text-align: center;">
<p>Поле</p></th>
<th style="text-align: center;">
<p>Тип</p></th>
<th style="text-align: center;">
<p>Описание</p></th>
<th style="text-align: center;">
<p>Пример значения</p></th></tr>
<tr>
<td>
<p>rule_name</p></td>
<td>
<p>string</p></td>
<td>
<p>Агент генерирует события на базе правил, зафиксированных в используемом конфигурационном файле. В данном поле содержится наименование конкретного правила, на базе которого было сформировано соответствующее событие.</p></td>
<td>
<p>ProcessFound - Process Snapshot Info</p></td></tr>
<tr>
<td>
<p>event_id</p></td>
<td>
<p>number</p></td>
<td>
<p>Внутренний номер исходного события агента, на базе которого было сформировано обогащённое итоговое событие</p></td>
<td>
<p>47</p></td></tr>
<tr>
<td>
<p>event_type_vendor</p></td>
<td>
<p>string</p></td>
<td>
<p>Внутренний тип исходного события агента, на базе которого было сформировано обогащённое итоговое событие</p></td>
<td>
<p>ProcessFound</p></td></tr>
<tr>
<td>
<p>event_type</p></td>
<td>
<p>string</p></td>
<td>
<p>Тип события</p></td>
<td>
<p>ProcessInfo</p></td></tr>
<tr>
<td>
<p>event_utc_time</p></td>
<td>
<p>string</p></td>
<td>
<p>Время события в UTC</p></td>
<td>
<p>2023-07-10T06:20:50.967</p></td></tr>
<tr>
<td>
<p>event_uuid</p></td>
<td>
<p>string</p></td>
<td>
<p>Уникальный GUID-события</p></td>
<td>
<p>ad4f016f-2c11-4efb-bb08-127112dd0533</p></td></tr>
<tr>
<td>event_part</td>
<td>number</td>
<td>Номер порядковой части многосоставного события, не уместившегося в один JSON</td>
<td>2</td></tr>
<tr>
<td>event_parts</td>
<td>number</td>
<td>Для многосоставных событий, не уместившихся в один JSON - количество составных частей, на которое было поделено исходно событие</td>
<td>10</td></tr>
<tr>
<td>event_throttled</td>
<td>string</td>
<td>Служебное поле, указывающее на то, что в отношении потока однотипных событий был применён тротлинг</td>
<td>0c579a00598b44b0_300_0/2</td></tr>
<tr>
<td><span style="color: rgb(52,55,65);">op_func_name</span></td>
<td>string</td>
<td>Системный вызов, на базе которого было сформировано событие мониторинга. Заполняется только для тех событий, которые формируются на базе подсистемы audit ядра</td>
<td><span style="color: rgb(0,0,0);">openat</span></td></tr></tbody></table>
<h2>DeviceFields</h2>
<p>Набор полей, описывающих хост, с которого было получено событие.</p>
<table class="fixed-width wrapped" style="width: 81.00728%;"><colgroup><col style="width: 15.131086%;" /><col style="width: 8.464419%;" /><col style="width: 33.932583%;" /><col style="width: 42.397003%;" /></colgroup>
<tbody>
<tr>
<th style="text-align: center;">
<p>Поле</p></th>
<th style="text-align: center;">
<p>Тип</p></th>
<th style="text-align: center;">
<p>Описание</p></th>
<th style="text-align: center;">
<p>Пример значения</p></th></tr>
<tr>
<td>
<p>dev_fqdn</p></td>
<td>
<p>string</p></td>
<td>
<p>Имя хоста</p></td>
<td>
<p>msk03-test-infra-debian-srv-0</p></td></tr>
<tr>
<td>
<p>dev_ipv4</p></td>
<td>
<p>string</p></td>
<td>
<p>IP-адрес хоста, с которым агент &quot;пришёл&quot; на сервер управления. Заполняется только для хостов, на которых используется агент с централизованным управлением. В случае standalone версии не заполняется</p></td>
<td>
<p>10.3.132.113</p></td></tr>
<tr>
<td>
<p>dev_id</p></td>
<td>
<p>string</p></td>
<td>
<p>Уникальный идентификатор хоста, генерируемый агентом.&nbsp; Заполняется только для хостов, на которых используется агент с централизованным управлением. В случае standalone версии не заполняется</p></td>
<td>
<p><span style="color: rgb(23,43,77);">0ba5a3f2-db9f-4f99-ae8e-a23c75b0cd4c</span></p></td></tr>
<tr>
<td>
<p>dev_domain</p></td>
<td>
<p>string</p></td>
<td>
<p>Имя присоединенного Active Directory домена хоста. Заполняется только для хостов, присоединенных к домену</p></td>
<td>
<p>thdomain.loc</p></td></tr>
<tr>
<td>
<p>dev_os</p></td>
<td>
<p>string</p></td>
<td>
<p>Операционная система узла в формате <span style="color: rgb(23,43,77);">&lt;os&gt; &lt;version&gt; &lt;edition&gt; &lt;servicePack&gt; &lt;architecture&gt; #&lt;kernel&gt; [(role[, role]...)]. </span></p>
<p><span style="color: rgb(23,43,77);">Примеры значениий:</span></p>
<ul style="text-align: left;">
<li>Ubuntu 18.04 x86_32 #2.6.32-41-generic</li>
<li>Ubuntu 19.04 arm_64 #2.4.12</li>
<li>macOS 10.15.7 x86_64 #16.7.0</li>
<li>Windows 10 Professional x86_64 #10.0.19042</li>
<li>Windows Server 2016 Enterprise x86_64 #10.0.18071 (Domain Controller)</li></ul></td>
<td>
<p>Debian GNU/Linux 10 (buster) x86_64 #4.19.0-16-amd64</p></td></tr>
<tr>
<td>
<p>dev_os_type</p></td>
<td>
<p>string</p></td>
<td>
<p>Тип операционной систесы узла. Возможные значения:</p>
<ul style="text-align: left;">
<li>windows</li>
<li>linux</li>
<li>darwin</li></ul></td>
<td>
<p>linux</p></td></tr>
<tr>
<td>
<p title="">dev_uptime</p></td>
<td>
<p>number</p></td>
<td>
<p>Время непрерывной работы хоста - количество секунд с момента старта операционной система до момента формирования события</p></td>
<td>
<p>46332</p></td></tr>
<tr>
<td>dev_boot_time</td>
<td>string</td>
<td>Время загрузки хоста в формате ISO8601.</td>
<td>2023-10-02T09:53:45.666</td></tr>
<tr>
<td>dev_install_time</td>
<td>string</td>
<td>Время установки операционной системы в формате ISO8601.</td>
<td>2023-10-02T09:53:45.666</td></tr>
<tr>
<td>dev_install_age</td>
<td>number</td>
<td>Количество секунд с момента установки операционной системы до момента формирования события</td>
<td>46332</td></tr></tbody></table>
<h2>SensorFields</h2>
<p>Набор полей, описывающих агент, выполнивший генерацию события, и использованную конфигурацию.</p>
<table class="fixed-width wrapped" style="width: 81.3106%;"><colgroup><col style="width: 15.5224%;" /><col style="width: 7.76119%;" /><col style="width: 34.1791%;" /><col style="width: 42.5373%;" /></colgroup>
<tbody>
<tr>
<th style="text-align: center;">
<p>Поле</p></th>
<th style="text-align: center;">
<p>Тип</p></th>
<th style="text-align: center;">
<p>Описание</p></th>
<th style="text-align: center;">
<p>Пример значения</p></th></tr>
<tr>
<td>customer_id</td>
<td>string</td>
<td>
<p>Уникальный идентификатор лицензии.</p>
<p>Единый для всех агентов, подключенных к одному серверу управления и использующих одну лицензию.</p>
<p>Заполняется только для агентов, управляемых сервером.</p></td>
<td>00000001</td></tr>
<tr>
<td>sensor_groups</td>
<td>string</td>
<td>
<p>Список групп, в которые входит агент на сервере управления (и для которых включено отображение в событиях), разделенных символом &quot;|&quot;.</p>
<p>Заполняется только для агентов, управляемых сервером. Не заполняется для standalone-версии</p></td>
<td>AgentGroup1|AgentGroup2|AgentGroup3</td></tr>
<tr>
<td>
<p>sensor_verison</p></td>
<td>
<p>string</p></td>
<td>
<p>Версия модуля EDR</p></td>
<td>
<p>1.6.0</p></td></tr>
<tr>
<td>
<p>sensor_install_time</p></td>
<td>
<p>string</p></td>
<td>
<p>Время установки текущей версии агента в формате ISO8601.</p></td>
<td>
<p>2021-02-24T09:47:48.687</p></td></tr>
<tr>
<td>
<p>sensor_install_age</p></td>
<td>
<p>number</p></td>
<td>
<p>Количество секунд с момента установки текущей версии агента до момента формирования события</p></td>
<td>
<p>546424</p></td></tr>
<tr>
<td>
<p>sensor_cfg_version</p></td>
<td>
<p><span style="color: rgb(0,0,0);">string</span></p></td>
<td>
<p><span style="color: rgb(0,0,0);">Версия конфигурационного файла агента, использованного для сбора событий</span></p></td>
<td>
<p><span style="color: rgb(0,0,0);">202308302004</span></p></td></tr>
<tr>
<td>sensor_cfg_profile</td>
<td><span style="color: rgb(0,0,0);">string</span></td>
<td>Наименования профиля сбора событий, использованного агентом</td>
<td>HIGHNET</td></tr>
<tr>
<td>sensor_cfg_profile_id</td>
<td><span style="color: rgb(0,0,0);">string</span></td>
<td>Идентификатор профиля сбора событий, использованного агентом</td>
<td>1</td></tr></tbody></table>
<h2>InventoryFields</h2>
<p>Набор полей, описывающих параметры группы инвентаризации конфигурационного файла агента, на базе которой был выполнен сбор инвентаризационных данных.</p>
<table class="fixed-width wrapped" style="width: 81.9175%;"><colgroup><col style="width: 14.9629%;" /><col style="width: 8.51852%;" /><col style="width: 33.9259%;" /><col style="width: 42.5185%;" /></colgroup>
<tbody>
<tr>
<th style="text-align: center;">
<p>Поле</p></th>
<th style="text-align: center;">
<p>Тип</p></th>
<th style="text-align: center;">
<p>Описание</p></th>
<th style="text-align: center;">
<p>Пример значения</p></th></tr>
<tr>
<td>inventory_task_name</td>
<td>string</td>
<td><span style="color: rgb(0,51,102);">Имя группы сбора данных инвентаризация, указанное в конфигурации агента<span>&nbsp;</span></span><code style="text-align: left;">(provider: inventoryNG: eventGroups)</code><span style="color: rgb(23,43,77);">.</span></td>
<td>CommandOutput - Execute Iptables Inventory</td></tr>
<tr>
<td>inventory_session_id</td>
<td><span style="color: rgb(23,43,77);">number</span></td>
<td>
<p style="text-align: left;">Поле,<span>&nbsp;</span><span style="color: rgb(23,43,77);">однозначно идентифицирующее сессию сбора данных инвентаризации, в рамках которой было получено данное событие. Все события, полученные в рамках одной сессии сбора, будут иметь одинаковое значение inventory_session_id.</span></p></td>
<td>16962868350000004</td></tr>
<tr>
<td>inventory_op_type</td>
<td>string</td>
<td>
<p>Состояние инвентори записи (причина формирования события инвентаризация).</p>
<p>Возможные значения:</p>
<ul>
<li>Snapshot - первичное обнаружение объекта</li>
<li>Added - обнаружен новый элемент в процессе повторной инвентаризации, отсутствовавший в предыдущем snapshote-е (например, обнаружена новая учётная запись пользователя)</li>
<li>Deleted - обнаружено удалённый элемент в процессе повторной инвентаризации, присутствовавший в предыдущем snapshote-е, но отсутствующий в текущем (например, удалена учётная запись пользователя)</li>
<li>Modified - обнаружено изменённый элемент в процессе повторной инвентаризации (например, изменена домашняя директория учётной записи пользователя)</li></ul></td>
<td>Snapshot</td></tr></tbody></table>
<h2><span style="font-size: 20.0px;letter-spacing: -0.008em;">ProcessFields</span></h2>
<p>Базовый набор атрибутов процесса, выполнившего действие, для которого было сформировано событие, либо ассоциированного с объектом, для которого сформировано событие инвентаризации. Набор присутствует во всех событиях, описывающих объект или действие, привязанные к какому-либо процессу в системе.</p>
<p><br /></p>
<table class="fixed-width wrapped" style="width: 81.7962%;"><colgroup><col style="width: 14.5401%;" /><col style="width: 8.67952%;" /><col style="width: 33.9763%;" /><col style="width: 42.8042%;" /></colgroup>
<tbody>
<tr>
<th style="text-align: center;">
<p>Поле</p></th>
<th style="text-align: center;">
<p>Тип</p></th>
<th style="text-align: center;">
<p>Описание</p></th>
<th style="text-align: center;">
<p>Пример значения</p></th></tr>
<tr>
<td>
<p>proc_cmdline</p></td>
<td>
<p><span style="color: rgb(23,43,77);">string</span></p></td>
<td>
<p><span style="color: rgb(23,43,77);">Командная строка, использовавшаяся для запуска процесса</span></p></td>
<td>
<p>/usr/bin/atop -R -w /var/log/atop/atop_20231009 600</p></td></tr>
<tr>
<td>
<p>proc_guid</p></td>
<td>
<p><span style="color: rgb(23,43,77);">string</span></p></td>
<td>
<p><span style="color: rgb(23,43,77);">Уникальный идентификатор процесса, сгенерированный агентом, полученный из его PID, времени старта и идентификатора хоста</span></p></td>
<td>
<p>18c8d929-f4eb-505d-96ab-6f432f3688d9</p></td></tr>
<tr>
<td>
<p>proc_id</p></td>
<td>
<p><span style="color: rgb(23,43,77);">number</span></p></td>
<td>
<p><span style="color: rgb(23,43,77);">Идентификатор процесса (PID)</span></p></td>
<td>
<p>14035</p></td></tr>
<tr>
<td>
<p>proc_start_time</p></td>
<td>
<p><span style="color: rgb(23,43,77);">string</span></p></td>
<td>
<p>Время старта процесса в формате ISO8601</p></td>
<td>
<p>2023-07-10T06:14:18.230</p></td></tr>
<tr>
<td>
<p>proc_uptime</p></td>
<td>
<p>number</p></td>
<td>
<p>Число секунд, прошедших с момента старта процесса</p></td>
<td>
<p>64613</p></td></tr>
<tr>
<td>
<p>proc_chroot_status</p></td>
<td>
<p><span style="color: rgb(23,43,77);">string</span></p></td>
<td>
<p>Признак запуска процесса в chroot jail. Возможные значения:</p>
<ul>
<li>Yes</li>
<li>No</li>
<li>Unknown</li></ul></td>
<td>
<p>No</p></td></tr>
<tr>
<td>
<p>proc_cwd</p></td>
<td>
<p><span style="color: rgb(23,43,77);">string</span></p></td>
<td>
<p><span style="color: rgb(23,43,77);">Текущая директория на момент запуска процесса</span></p></td>
<td>
<p>/</p></td></tr>
<tr>
<td>
<p>proc_env</p></td>
<td>
<p style="text-align: left;"><span style="color: rgb(23,43,77);">string</span></p></td>
<td>
<p style="text-align: left;">Список известных на момент старта процесса переменных среды в формате k=v, разделенных символом &quot;|&quot;.</p>
<p style="text-align: left;">Поле должно содержать значения только тех переменных, которые указаны во внутреннем конфигурационном файле EDR</p></td>
<td>
<p>&quot;PATH=/usr/local/<a href="http://sbin/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin">sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin</a>&quot; | &quot;SHELL=/bin/bash&quot; | &quot;SUDO_COMMAND=/usr/bin/su&quot; | &quot;SUDO_USER=a.rtest&quot; | &quot;SUDO_UID=1000&quot; | &quot;SUDO_GID=1000&quot;</p></td></tr>
<tr>
<td>
<p>proc_file_path</p></td>
<td>
<p><span style="color: rgb(23,43,77);">string</span></p></td>
<td>
<p><span style="color: rgb(23,43,77);">Путь к исполняемому файлу процесса.</span></p></td>
<td>
<p>/usr/bin/atop</p></td></tr>
<tr>
<td>
<p>proc_file_size</p></td>
<td>
<p>number</p></td>
<td>
<p>Размер исполняемого файла процесса в байтах</p></td>
<td>
<p>28216</p></td></tr>
<tr>
<td>
<p>proc_file_md5</p></td>
<td>
<p><span style="color: rgb(23,43,77);">string</span></p></td>
<td>
<p><span style="color: rgb(23,43,77);">MD5 хэш от содержимого</span></p></td>
<td>
<p>3F48A33CC1FCE59FF2DF86429151C0E0</p></td></tr>
<tr>
<td>
<p>proc_file_sha1</p></td>
<td>
<p><span style="color: rgb(23,43,77);">string</span></p></td>
<td>
<p><span style="color: rgb(23,43,77);">SHA1 хэш от содержимого</span></p></td>
<td>
<p><span style="color: rgb(23,43,77);">3E592FDE7C42570703B6EA7131A5C53FC9914EBB</span></p></td></tr>
<tr>
<td>
<p>proc_file_sha256</p></td>
<td>
<p><span style="color: rgb(23,43,77);">string</span></p></td>
<td>
<p><span style="color: rgb(23,43,77);">SHA256 хэш от содержимого</span></p></td>
<td>
<p>45B6CCF8EB99B880DE0B6143C1865A903A4659CFB96CA9D66CAEB7D6E9CCFC2D</p></td></tr>
<tr>
<td>
<p>proc_file_type</p></td>
<td>
<p><span style="color: rgb(23,43,77);">string</span></p></td>
<td>
<p>Тип объекта файловой системы, расположенного по пути исполняемого файла процесса. Возможные значения:</p>
<ul style="text-align: left;">
<li><code>File</code>,</li>
<li><code>Directory</code>,&nbsp;</li>
<li><code>Link</code>,</li>
<li><code>Socket</code>,&nbsp;</li>
<li><code>Pipe</code>,</li>
<li><code>Block Device</code>,</li>
<li><code>Character Device</code>.</li></ul></td>
<td>
<p>File</p></td></tr>
<tr>
<td>
<p>proc_file_tgt_path</p></td>
<td>
<p><span style="color: rgb(23,43,77);">string</span></p></td>
<td>
<p>Путь, на который указывает символическая ссылка из proc_file_path.</p>
<p>Заполняется только в случае, если путь к исполняемому файлу процесса является символической ссылкой (proc_file_type = Link)</p></td>
<td>
<p>/usr/sbin/xtables-legacy-multi</p></td></tr>
<tr>
<td>
<p>proc_file_tgt_ace_mask</p></td>
<td>
<p><span style="color: rgb(23,43,77);">string</span></p></td>
<td>
<p>Маска атрибутов файлового объекта, на который указывает символическая ссылка из proc_file_path, в формате unix extended file mode.</p>
<p>Заполняется только в случае, если путь к исполняемому файлу процесса является символической ссылкой (proc_file_type = Link)</p></td>
<td>
<p>0100755</p></td></tr>
<tr>
<td>proc_file_tgt_size</td>
<td>
<p>number</p></td>
<td>
<p>Размер файлового объекта, на который указывает символическая ссылка из proc_file_path в байтах</p>
<p>Заполняется только в случае, если путь к исполняемому файлу процесса является символической ссылкой (proc_file_type = Link)</p></td>
<td>99296</td></tr>
<tr>
<td>
<p>proc_file_app_md5</p></td>
<td>
<p><span style="color: rgb(23,43,77);">string</span></p></td>
<td>
<p><span style="color: rgb(23,43,77);">Эталонный MD5-хэш исполняемый файл процесса, хранящийся в БД менеджера пакетов, если доступен</span></p></td>
<td>
<p>3F48A33CC1FCE59FF2DF86429151C0E0</p></td></tr>
<tr>
<td>
<p>proc_file_app_sha1</p></td>
<td>
<p><span style="color: rgb(23,43,77);">string</span></p></td>
<td>
<p><span style="color: rgb(23,43,77);">Эталонный SHA1-хэш исполняемый файл процесса, хранящийся в БД менеджера пакетов, если доступен</span></p></td>
<td>
<p><span style="color: rgb(23,43,77);">3E592FDE7C42570703B6EA7131A5C53FC9914EBB</span></p></td></tr>
<tr>
<td>
<p>proc_file_app_sha256</p></td>
<td>
<p><span style="color: rgb(23,43,77);">string</span></p></td>
<td>
<p><span style="color: rgb(23,43,77);">Эталонный SHA256-хэш исполняемый файл процесса, хранящийся в БД менеджера пакетов, если доступен</span></p></td>
<td>
<p>45B6CCF8EB99B880DE0B6143C1865A903A4659CFB96CA9D66CAEB7D6E9CCFC2D</p></td></tr>
<tr>
<td>
<p>proc_file_app_productname</p></td>
<td>
<p style="text-align: left;"><span style="color: rgb(23,43,77);">string</span></p></td>
<td>
<p style="text-align: left;">Имя пакета, к которому принадлежит исполняемый файл процесса. Если файл не является частью установленного пакета, то поле имеет значение &quot;<code>NOT FOUND</code>&quot;.</p>
<p style="text-align: left;">В случае, если инвентаризация установленных пакетов в системе еще не проводилась, поле будет принимать значение<span>&nbsp;</span><code>DATA UNAVAILABLE</code>&nbsp;до выполнения модулем первой успешной инвентаризации установленных пакетов.</p></td>
<td>
<p>atop</p></td></tr>
<tr>
<td>
<p>proc_file_app_version</p></td>
<td>
<p><span style="color: rgb(23,43,77);">string</span></p></td>
<td>
<p><span style="color: rgb(23,43,77);">Версия пакета, к которому принадлежит исполняемый файл процесса</span></p></td>
<td>
<p>2.4.0-3</p></td></tr>
<tr>
<td>
<p>proc_file_ace_mask</p></td>
<td>
<p><span style="color: rgb(23,43,77);">string</span></p></td>
<td>
<p>Маска атрибутов исполняемого файла процесса в формате unix extended file mode (e.g. &quot;0100664&quot;).</p></td>
<td>
<p>100755</p></td></tr>
<tr>
<td>
<p>proc_file_owner_id</p></td>
<td>
<p>number</p></td>
<td>
<p>Идентификатор пользователя-владельца исполняемого файла процесса</p></td>
<td>
<p>0</p></td></tr>
<tr>
<td>
<p>proc_file_owner_name</p></td>
<td>
<p><span style="color: rgb(23,43,77);">string</span></p></td>
<td>
<p>Имя пользователя-владельца исполняемого файла процесса</p></td>
<td>
<p>root</p></td></tr>
<tr>
<td>
<p>proc_file_group_id</p></td>
<td>
<p>number</p></td>
<td>
<p>Идентификатор группы-владельца исполняемого файла процесса</p></td>
<td>
<p>0</p></td></tr>
<tr>
<td>
<p>proc_file_group_name</p></td>
<td>
<p><span style="color: rgb(23,43,77);">string</span></p></td>
<td>
<p>Имя группы-владельца исполняемого файла процесса</p></td>
<td>
<p>root</p></td></tr>
<tr>
<td>
<p>proc_file_inode</p></td>
<td>
<p>number</p></td>
<td>
<p>Inode исполняемого файла процесса, <span style="color: rgb(23,43,77);">однозначно идентифицирующий объект файловой системы</span></p></td>
<td>
<p>664993</p></td></tr>
<tr>
<td>
<p>proc_file_inode_flags</p></td>
<td>
<p><span style="color: rgb(23,43,77);">string</span></p></td>
<td>
<p>Inode-флаги, присвоенные исполняемому файлу процесса в формате аналогичном утилите lstattr.</p>
<p>Подробнее см $ man 7 chattr.</p></td>
<td>
<p>--------------e-------</p></td></tr>
<tr>
<td>
<p>proc_file_nlink</p></td>
<td>
<p>number</p></td>
<td>
<p>Количество жестких ссылок (hard links) на исполняемый файл процесса (количество других объектов в системе с тем же значением inode)</p></td>
<td>
<p>2</p></td></tr>
<tr>
<td>
<p>proc_file_atime</p></td>
<td>
<p><span style="color: rgb(23,43,77);">string</span></p></td>
<td>
<p>Время последнего доступа к исполняемому файлу процесса в формате ISO8601</p></td>
<td>
<p><span style="color: rgb(23,43,77);">2021-07-29T10:49:30.001</span></p></td></tr>
<tr>
<td>
<p>proc_file_crtime</p></td>
<td>
<p style="text-align: left;"><span style="color: rgb(23,43,77);">string</span></p></td>
<td>
<p style="text-align: left;">Время создания исполняемого файла процесса в формате<span>&nbsp;</span><code>ISO8601</code>. Доступно с&nbsp;Linux<span>&nbsp;</span><span style="color: rgb(48,48,48);text-decoration: none;">4.11+ (<a href="https://man7.org/linux/man-pages/man2/statx.2.html#VERSIONS" class="external-link">ref</a>)</span></p></td>
<td>
<p><span style="color: rgb(23,43,77);">2021-07-28T03:04:59.478</span></p></td></tr>
<tr>
<td>
<p>proc_file_mtime</p></td>
<td>
<p><span style="color: rgb(23,43,77);">string</span></p></td>
<td>
<p>Время последнего изменения исполняемого файла процесса в формате ISO8601</p></td>
<td>
<p><span style="color: rgb(23,43,77);">2021-07-28T03:05:59.478</span></p></td></tr>
<tr>
<td>
<p>proc_file_mage</p></td>
<td>
<p>number</p></td>
<td>
<p>Число секунд, прошедших с момента&nbsp; последнего изменения исполняемого файла процесса</p></td>
<td>
<p>148428933</p></td></tr>
<tr>
<td>
<p>proc_file_age</p></td>
<td>
<p>number</p></td>
<td>
<p>Число секунд, прошедших с момента&nbsp; последнего создания исполняемого файла процесса</p></td>
<td>
<p>102753412</p></td></tr>
<tr>
<td>
<p>proc_usr_e_id</p></td>
<td>
<p style="text-align: left;">number</p></td>
<td>
<p style="text-align: left;">Идентификатор эффективного пользователя процесса - пользователь, под правами которого процесс работает в данный момент. Отсутствует, если процесс запущен в chroot jail. Подробнее см.<span>&nbsp;</span><code><a href="https://man7.org/linux/man-pages/man7/credentials.7.html" class="external-link">$ man 7 credentials</a></code>.</p></td>
<td>
<p>0</p></td></tr>
<tr>
<td>
<p>proc_usr_e_name</p></td>
<td>
<p><span style="color: rgb(23,43,77);">string</span></p></td>
<td>
<p>Имя эффективного пользователя процесса - пользователь, под правами которого процесс работает в данный момент. Отсутствует, если процесс запущен в chroot jail. Подробнее см.<span>&nbsp;</span><code><a class="external-link" href="https://man7.org/linux/man-pages/man7/credentials.7.html">$ man 7 credentials</a></code>.</p></td>
<td>
<p>root</p></td></tr>
<tr>
<td>
<p>proc_usr_r_id</p></td>
<td>
<p style="text-align: left;">number</p></td>
<td>
<p style="text-align: left;">Идентификатор реального пользователя процесса - пользователь, из под которого был выполнен запуск процесса. Отсутствует, если процесс запущен в chroot jail. Подробнее см.<span>&nbsp;</span><code><a class="external-link" href="https://man7.org/linux/man-pages/man7/credentials.7.html">$ man 7 credentials</a></code>.</p></td>
<td>
<p>0</p></td></tr>
<tr>
<td>
<p>proc_usr_r_name</p></td>
<td>
<p><span style="color: rgb(23,43,77);">string</span></p></td>
<td>
<p>Имя реального пользователя процесса - пользователь, из под которого был выполнен запуск процесса. Отсутствует, если процесс запущен в chroot jail. Подробнее см.<span>&nbsp;</span><code><a class="external-link" href="https://man7.org/linux/man-pages/man7/credentials.7.html">$ man 7 credentials</a></code>.</p></td>
<td>
<p>root</p></td></tr>
<tr>
<td>
<p>proc_group_e_id</p></td>
<td>
<p style="text-align: left;">number</p></td>
<td>
<p style="text-align: left;">Идентификатор эффективной группы процесса - группа, с правами которой процесс работает в данный момент. Отсутствует, если процесс запущен в chroot jail. Подробнее см.<span>&nbsp;</span><code><a class="external-link" href="https://man7.org/linux/man-pages/man7/credentials.7.html">$ man 7 credentials</a></code>.</p></td>
<td>
<p>0</p></td></tr>
<tr>
<td>
<p>proc_group_e_name</p></td>
<td>
<p><span style="color: rgb(23,43,77);">string</span></p></td>
<td>
<p>Имя эффективной группы процесса - группа, с правами которой процесс работает в данный момент. Отсутствует, если процесс запущен в chroot jail. Подробнее см.<span>&nbsp;</span><code><a href="https://man7.org/linux/man-pages/man7/credentials.7.html" class="external-link">$ man 7 credentials</a></code>.</p></td>
<td>
<p>root</p></td></tr>
<tr>
<td>
<p>proc_group_r_id</p></td>
<td>
<p>number</p></td>
<td>
<p>Идентификатор реальной группы процесса - группа, из под которой был выполнен запуск процесса. Отсутствует, если процесс запущен в chroot jail. Подробнее см.<span>&nbsp;</span><code><a href="https://man7.org/linux/man-pages/man7/credentials.7.html" class="external-link">$ man 7 credentials</a></code>.</p></td>
<td>
<p>0</p></td></tr>
<tr>
<td>
<p>proc_group_r_name</p></td>
<td>
<p><span style="color: rgb(23,43,77);">string</span></p></td>
<td>
<p>Имя реальной группы процесса - группа, из под которой был выполнен запуск процесса. Отсутствует, если процесс запущен в chroot jail. Подробнее см.<span>&nbsp;</span><code><a class="external-link" href="https://man7.org/linux/man-pages/man7/credentials.7.html">$ man 7 credentials</a></code>.</p></td>
<td>
<p>root</p></td></tr>
<tr>
<td>
<p>proc_session_id</p></td>
<td>
<p>number</p></td>
<td>
<p>ID сессии процесса (PID лидера группы процессов). Подробнее см $ man 2 setsid.</p></td>
<td>
<p>14035</p></td></tr>
<tr>
<td>
<p>proc_usr_audit_id</p></td>
<td>
<p style="text-align: left;">number</p></td>
<td>
<p style="text-align: left;">Идентификатор пользователя, создавшего пользовательскую сессию, в рамках которой был запущен процесс. Данный пользователь наследуется всеми процессами, запущенными в сессии, включая имперсонированные, и не меняется на всем протяжении существования пользовательской сессии.</p>
<p style="text-align: left;">См.<span>&nbsp;</span><code>/proc/&lt;pid&gt;/loginid</code>.</p></td>
<td>
<p>1017</p></td></tr>
<tr>
<td>
<p>proc_usr_audit_name</p></td>
<td>
<p style="text-align: left;"><span style="color: rgb(23,43,77);">string</span></p></td>
<td>
<p style="text-align: left;">Имя пользователя, создавшего пользовательскую сессию, в рамках которой был запущен процесс. Данный пользователь наследуется всеми процессами, запущенными в сессии, включая имперсонированные, и не меняется на всем протяжении существования пользовательской сессии.</p>
<p style="text-align: left;">См.<span>&nbsp;</span><code>/proc/&lt;pid&gt;/loginid</code>.</p></td>
<td>
<p>testuser</p></td></tr>
<tr>
<td>
<p><span style="color: rgb(52,55,65);">proc_term_name</span></p></td>
<td>
<p><span style="color: rgb(23,43,77);">string</span></p></td>
<td>
<p><span style="color: rgb(23,43,77);">Имя TTY устройства, к которому привязан запущенный процесс</span></p></td>
<td>
<p>pts/0</p></td></tr>
<tr>
<td>
<p><span style="color: rgb(52,55,65);">proc_term_src_ipv4</span></p></td>
<td>
<p><span style="color: rgb(23,43,77);">string</span></p></td>
<td>
<p><span style="color: rgb(23,43,77);">IPv4 адрес клиента в случае, если TTY привязан к удаленному подключению</span></p></td>
<td>
<p><span style="color: rgb(0,0,0);">172.21.194.248</span></p></td></tr>
<tr>
<td>
<p><span style="color: rgb(52,55,65);">proc_term_src_ipv6</span></p></td>
<td>
<p><span style="color: rgb(23,43,77);">string</span></p></td>
<td>
<p><span style="color: rgb(23,43,77);">IPv6 адрес клиента в случае, если TTY привязан к удаленному подключению</span></p></td>
<td>
<p>fe80::6860:da10:6db5:c80a</p></td></tr>
<tr>
<td>
<p><span style="color: rgb(52,55,65);">proc_term_session_id</span></p></td>
<td>
<p><span style="color: rgb(23,43,77);">number</span></p></td>
<td>
<p><span style="color: rgb(23,43,77);">Идентификатор логон сессии (не путать с сессией процесса). Используется в loginctl для управления логин сессиями. Остается постоянным у всех дочерних процессов логин сессии, не зависит от создания новых сессий процессов (setsid).</span></p>
<p>Получение</p>
<ul>
<li>loginctl list-sessions</li>
<li>cat /proc/$pid/<a class="external-link" href="https://dri.freedesktop.org/docs/drm/admin-guide/abi-stable.html#audit-login-session-id">sessionid</a></li>
<li><a class="external-link" href="https://man7.org/linux/man-pages/man3/audit_get_session.3.html">uin32_t audit_get_session(void);</a></li></ul></td>
<td><span style="color: rgb(23,43,77);">14673</span></td></tr>
<tr>
<td>proc_cap_pb</td>
<td>number</td>
<td>Набор запрещенных возможностей процесса (Bounding)</td>
<td>137438953471</td></tr>
<tr>
<td>proc_cap_pb_text</td>
<td><span style="color: rgb(23,43,77);">string</span></td>
<td>Список текстовых имён запрещенных возможностей процесса (Bounding), <span style="color: rgb(23,43,77);">разделённых &quot;|&quot;</span></td>
<td><span style="color: rgb(23,43,77);">CHOWN|NET_ADMIN</span></td></tr>
<tr>
<td>proc_cap_pe</td>
<td>number</td>
<td>Набор эффективных возможностей процесса (Effective)</td>
<td>137438953471</td></tr>
<tr>
<td>proc_cap_pe_text</td>
<td><span style="color: rgb(23,43,77);">string</span></td>
<td>Список текстовых имён эффективных возможностей процесса (Effective), <span style="color: rgb(23,43,77);">разделённых &quot;|&quot;</span></td>
<td><span style="color: rgb(23,43,77);">CHOWN|NET_ADMIN</span></td></tr>
<tr>
<td>proc_cap_pp</td>
<td>number</td>
<td>Набор разрешенных возможностей процесса (Permitted)</td>
<td>137438953471</td></tr>
<tr>
<td>proc_cap_pp_text</td>
<td><span style="color: rgb(23,43,77);">string</span></td>
<td>Список текстовых имён разрешенных возможностей процесса (Permitted), <span style="color: rgb(23,43,77);">разделённых &quot;|&quot;</span></td>
<td><span style="color: rgb(23,43,77);">CHOWN|NET_ADMIN</span></td></tr>
<tr>
<td>
<p><span style="color: rgb(52,55,65);">proc_cap_pi</span></p></td>
<td>
<p><span style="color: rgb(23,43,77);">number</span></p></td>
<td>
<p><span style="color: rgb(23,43,77);">Набор унаследованных возможностей процесса (Inheritable)</span></p></td>
<td>
<p><span style="color: rgb(23,43,77);">15732826</span></p></td></tr>
<tr>
<td>
<p><span style="color: rgb(52,55,65);">proc_cap_pi_text</span></p></td>
<td>
<p><span style="color: rgb(23,43,77);">string</span></p></td>
<td>
<p><span style="color: rgb(23,43,77);">Список текстовых имён унаследованных возможностей процесса (Inheritable), разделённых &quot;|&quot;</span></p></td>
<td>
<p><span style="color: rgb(23,43,77);">CHOWN|NET_ADMIN</span></p></td></tr>
<tr>
<td>
<p><span style="color: rgb(52,55,65);">proc_cap_pa</span></p></td>
<td>
<p><span style="color: rgb(23,43,77);">number</span></p></td>
<td>
<p><span style="color: rgb(23,43,77);">Набор возможностей окружающей среды процесса (Ambient)</span></p></td>
<td>
<p><span style="color: rgb(23,43,77);">15732826</span></p></td></tr>
<tr>
<td>
<p><span style="color: rgb(52,55,65);">proc_cap_pa_text</span></p></td>
<td>
<p><span style="color: rgb(23,43,77);">string</span></p></td>
<td>
<p><span style="color: rgb(23,43,77);">Список текстовых имён возможностей окружающей среды процесса (Ambient), разделённых &quot;|&quot;</span></p></td>
<td>
<p><span style="color: rgb(23,43,77);">CHOWN|NET_ADMIN</span></p></td></tr>
<tr>
<td>
<p>proc_issnapshot</p></td>
<td>
<p style="text-align: left;"><span style="color: rgb(23,43,77);">bool</span></p></td>
<td>
<p style="text-align: left;"><span style="color: rgb(23,43,77);">Признак, указывающий на то, что запуск процесса произошёл до старта агента.&nbsp;</span></p></td>
<td>
<p><span style="color: rgb(23,43,77);">true</span></p></td></tr>
<tr>
<td>proc_file_yara_*</td>
<td><a href="#YaraProcessImageFields" rel="nofollow">YaraProcessImageFields</a></td>
<td><span style="color: rgb(23,43,77);">Набор полей, содержащих результаты yara-сканирования исполняемого файла процесса. Добавляется только в том случае, если EDR-правило, на базе которого было сформировано соответствующее событие, вызывает yara-сканирование исполняемогой файла процесса</span></td>
<td><span style="color: rgb(23,43,77);"><br /></span></td></tr>
<tr>
<td>proc_yara_*</td>
<td><a href="#YaraProcessFields" rel="nofollow">YaraProcessFields</a></td>
<td><span style="color: rgb(23,43,77);">Набор полей, содержащих результаты yara-сканирования памяти процесса. Добавляется только в том случае, если EDR-правило, на базе которого было сформировано соответствующее событие, вызывает yara-сканирование памяти процесса</span></td>
<td><span style="color: rgb(23,43,77);"><br /></span></td></tr></tbody></table>
<h2>ParentProcessFields</h2>
<p>Базовый набор атрибутов родительского процесса. Набор присутствует во всех событиях, описывающих объект или действие, привязанные к какому-либо процессу в системе.</p>
<table class="fixed-width wrapped" style="width: 82.0995%;"><colgroup><col style="width: 14.4864%;" /><col style="width: 8.20399%;" /><col style="width: 38.2853%;" /><col style="width: 38.9505%;" /></colgroup>
<tbody>
<tr>
<th style="text-align: center;">
<p>Поле</p></th>
<th style="text-align: center;">
<p>Тип</p></th>
<th style="text-align: center;">
<p>Описание</p></th>
<th style="text-align: center;">
<p>Пример значения</p></th></tr>
<tr>
<td>
<p>proc_p_cmdline</p></td>
<td>
<p><span style="color: rgb(23,43,77);">string</span></p></td>
<td>
<p><span style="color: rgb(23,43,77);">Командная строка, использовавшаяся для запуска процесса</span></p></td>
<td>
<p>/usr/bin/atop -R -w /var/log/atop/atop_20231009 600</p></td></tr>
<tr>
<td>
<p>proc_p_guid</p></td>
<td>
<p><span style="color: rgb(23,43,77);">string</span></p></td>
<td>
<p><span style="color: rgb(23,43,77);">Уникальный идентификатор процесса, сгенерированный агентом, полученный из его PID, времени старта и идентификатора хоста</span></p></td>
<td>
<p>18c8d929-f4eb-505d-96ab-6f432f3688d9</p></td></tr>
<tr>
<td>
<p>proc_p_id</p></td>
<td>
<p><span style="color: rgb(23,43,77);">number</span></p></td>
<td>
<p><span style="color: rgb(23,43,77);">Идентификатор процесса (PID)</span></p></td>
<td>
<p>14035</p></td></tr>
<tr>
<td>
<p>proc_p_start_time</p></td>
<td>
<p><span style="color: rgb(23,43,77);">string</span></p></td>
<td>
<p>Время старта процесса в формате ISO8601</p></td>
<td>
<p>2023-07-10T06:14:18.230</p></td></tr>
<tr>
<td>
<p>proc_p_uptime</p></td>
<td>
<p>number</p></td>
<td>
<p>Число секунд, прошедших с момента старта процесса</p></td>
<td>
<p>64613</p></td></tr>
<tr>
<td>
<p>proc_p_chroot_status</p></td>
<td>
<p><span style="color: rgb(23,43,77);">string</span></p></td>
<td>
<p>Признак запуска процесса в chroot jail. Возможные значения:</p>
<ul>
<li>Yes</li>
<li>No</li>
<li>Unknown</li></ul></td>
<td>
<p>No</p></td></tr>
<tr>
<td>
<p>proc_p_cwd</p></td>
<td>
<p><span style="color: rgb(23,43,77);">string</span></p></td>
<td>
<p><span style="color: rgb(23,43,77);">Текущая директория на момент запуска процесса</span></p></td>
<td>
<p>/</p></td></tr>
<tr>
<td>
<p>proc_p_file_path</p></td>
<td>
<p><span style="color: rgb(23,43,77);">string</span></p></td>
<td>
<p><span style="color: rgb(23,43,77);">Путь к исполняемому файлу процесса.</span></p></td>
<td>
<p>/usr/bin/atop</p></td></tr>
<tr>
<td>
<p>proc_p_file_size</p></td>
<td>
<p><span style="color: rgb(23,43,77);">string</span></p></td>
<td>
<p>Размер исполняемого файла процесса в байтах</p></td>
<td>
<p>28216</p></td></tr>
<tr>
<td>
<p>proc_p_file_md5</p></td>
<td>
<p><span style="color: rgb(23,43,77);">string</span></p></td>
<td>
<p><span style="color: rgb(23,43,77);">MD5 хэш от содержимого</span></p></td>
<td>
<p>3F48A33CC1FCE59FF2DF86429151C0E0</p></td></tr>
<tr>
<td>
<p>proc_p_file_sha1</p></td>
<td>
<p><span style="color: rgb(23,43,77);">string</span></p></td>
<td>
<p><span style="color: rgb(23,43,77);">SHA1 хэш от содержимого</span></p></td>
<td>
<p><span style="color: rgb(23,43,77);">3E592FDE7C42570703B6EA7131A5C53FC9914EBB</span></p></td></tr>
<tr>
<td>
<p>proc_p_file_sha256</p></td>
<td>
<p><span style="color: rgb(23,43,77);">string</span></p></td>
<td>
<p><span style="color: rgb(23,43,77);">SHA256 хэш от содержимого</span></p></td>
<td>
<p>45B6CCF8EB99B880DE0B6143C1865A903A4659CFB96CA9D66CAEB7D6E9CCFC2D</p></td></tr>
<tr>
<td>
<p>proc_p_usr_e_id</p></td>
<td>
<p style="text-align: left;">number</p></td>
<td>
<p style="text-align: left;">Идентификатор эффективного пользователя процесса - пользователь, под правами которого процесс работает в данный момент. Отсутствует, если процесс запущен в chroot jail. Подробнее см.<span>&nbsp;</span><code><a href="https://man7.org/linux/man-pages/man7/credentials.7.html" class="external-link">$ man 7 credentials</a></code>.</p></td>
<td>
<p>0</p></td></tr>
<tr>
<td>
<p>proc_p_usr_e_name</p></td>
<td>
<p><span style="color: rgb(23,43,77);">string</span></p></td>
<td>
<p>Имя эффективного пользователя процесса - пользователь, под правами которого процесс работает в данный момент. Отсутствует, если процесс запущен в chroot jail. Подробнее см.<span>&nbsp;</span><code><a class="external-link" href="https://man7.org/linux/man-pages/man7/credentials.7.html">$ man 7 credentials</a></code>.</p></td>
<td>
<p>root</p></td></tr>
<tr>
<td>
<p>proc_p_usr_r_id</p></td>
<td>
<p style="text-align: left;">number</p></td>
<td>
<p style="text-align: left;">Идентификатор реального пользователя процесса - пользователь, из под которого был выполнен запуск процесса. Отсутствует, если процесс запущен в chroot jail. Подробнее см.<span>&nbsp;</span><code><a href="https://man7.org/linux/man-pages/man7/credentials.7.html" class="external-link">$ man 7 credentials</a></code>.</p></td>
<td>
<p>0</p></td></tr>
<tr>
<td>
<p>proc_p_usr_r_name</p></td>
<td>
<p><span style="color: rgb(23,43,77);">string</span></p></td>
<td>
<p>Имя реального пользователя процесса - пользователь, из под которого был выполнен запуск процесса. Отсутствует, если процесс запущен в chroot jail. Подробнее см.<span>&nbsp;</span><code><a class="external-link" href="https://man7.org/linux/man-pages/man7/credentials.7.html">$ man 7 credentials</a></code>.</p></td>
<td>
<p>root</p></td></tr>
<tr>
<td>
<p>proc_p_group_e_id</p></td>
<td>
<p style="text-align: left;">number</p></td>
<td>
<p style="text-align: left;">Идентификатор эффективной группы процесса - группа, с правами которой процесс работает в данный момент. Отсутствует, если процесс запущен в chroot jail. Подробнее см.<span>&nbsp;</span><code><a href="https://man7.org/linux/man-pages/man7/credentials.7.html" class="external-link">$ man 7 credentials</a></code>.</p></td>
<td>
<p>0</p></td></tr>
<tr>
<td>
<p>proc_p_group_e_name</p></td>
<td>
<p><span style="color: rgb(23,43,77);">string</span></p></td>
<td>
<p>Имя эффективной группы процесса - группа, с правами которой процесс работает в данный момент. Отсутствует, если процесс запущен в chroot jail. Подробнее см.<span>&nbsp;</span><code><a href="https://man7.org/linux/man-pages/man7/credentials.7.html" class="external-link">$ man 7 credentials</a></code>.</p></td>
<td>
<p>root</p></td></tr>
<tr>
<td>
<p>proc_p_group_r_id</p></td>
<td>
<p>number</p></td>
<td>
<p>Идентификатор реальной группы процесса - группа, из под которой был выполнен запуск процесса. Отсутствует, если процесс запущен в chroot jail. Подробнее см.<span>&nbsp;</span><code><a href="https://man7.org/linux/man-pages/man7/credentials.7.html" class="external-link">$ man 7 credentials</a></code>.</p></td>
<td>
<p>0</p></td></tr>
<tr>
<td>
<p>proc_p_group_r_name</p></td>
<td>
<p><span style="color: rgb(23,43,77);">string</span></p></td>
<td>
<p>Имя реальной группы процесса - группа, из под которой был выполнен запуск процесса. Отсутствует, если процесс запущен в chroot jail. Подробнее см.<span>&nbsp;</span><code><a href="https://man7.org/linux/man-pages/man7/credentials.7.html" class="external-link">$ man 7 credentials</a></code>.</p></td>
<td>
<p>root</p></td></tr>
<tr>
<td>
<p>proc_p_session_id</p></td>
<td>
<p>number</p></td>
<td>
<p>ID сессии процесса (PID лидера группы процессов). Подробнее см $ man 2 setsid.</p></td>
<td>
<p>14035</p></td></tr>
<tr>
<td>
<p>proc_p_usr_audit_id</p></td>
<td>
<p style="text-align: left;">number</p></td>
<td>
<p style="text-align: left;">Идентификатор пользователя, создавшего пользовательскую сессию, в рамках которой был запущен процесс. Данный пользователь наследуется всеми процессами, запущенными в сессии, включая имперсонированные, и не меняется на всем протяжении существования пользовательской сессии.</p>
<p style="text-align: left;">См.<span>&nbsp;</span><code>/proc/&lt;pid&gt;/loginid</code>.</p></td>
<td>
<p>1017</p></td></tr>
<tr>
<td>
<p>proc_p_usr_audit_name</p></td>
<td>
<p style="text-align: left;"><span style="color: rgb(23,43,77);">string</span></p></td>
<td>
<p style="text-align: left;">Имя пользователя, создавшего пользовательскую сессию, в рамках которой был запущен процесс. Данный пользователь наследуется всеми процессами, запущенными в сессии, включая имперсонированные, и не меняется на всем протяжении существования пользовательской сессии.</p>
<p style="text-align: left;">См.<span>&nbsp;</span><code>/proc/&lt;pid&gt;/loginid</code>.</p></td>
<td>
<p>testuser</p></td></tr>
<tr>
<td>
<p><span style="color: rgb(52,55,65);">proc_p_term_name</span></p></td>
<td>
<p><span style="color: rgb(23,43,77);">string</span></p></td>
<td>
<p><span style="color: rgb(23,43,77);">Имя TTY устройства, к которому привязан запущенный процесс</span></p></td>
<td>
<p>pts/0</p></td></tr>
<tr>
<td>
<p><span style="color: rgb(52,55,65);">proc_p_term_src_ipv4</span></p></td>
<td>
<p><span style="color: rgb(23,43,77);">string</span></p></td>
<td>
<p><span style="color: rgb(23,43,77);">IPv4 адрес клиента в случае, если TTY привязан к удаленному подключению</span></p></td>
<td>
<p><span style="color: rgb(0,0,0);">172.21.194.248</span></p></td></tr>
<tr>
<td>
<p><span style="color: rgb(52,55,65);">proc_p_term_src_ipv6</span></p></td>
<td>
<p><span style="color: rgb(23,43,77);">string</span></p></td>
<td>
<p><span style="color: rgb(23,43,77);">IPv6 адрес клиента в случае, если TTY привязан к удаленному подключению</span></p></td>
<td>
<p>fe80::6860:da10:6db5:c80a</p></td></tr>
<tr>
<td>
<p><span style="color: rgb(52,55,65);">proc_p_term_session_id</span></p></td>
<td>
<p><span style="color: rgb(23,43,77);">number</span></p></td>
<td>
<p><span style="color: rgb(23,43,77);">Идентификатор логон сессии (не путать с сессией процесса). Используется в loginctl для управления логин сессиями. Остается постоянным у всех дочерних процессов логин сессии, не зависит от создания новых сессий процессов (setsid).</span></p>
<p>Получение</p>
<ul>
<li>loginctl list-sessions</li>
<li>cat /proc/$pid/<a class="external-link" href="https://dri.freedesktop.org/docs/drm/admin-guide/abi-stable.html#audit-login-session-id">sessionid</a></li>
<li><a class="external-link" href="https://man7.org/linux/man-pages/man3/audit_get_session.3.html">uin32_t audit_get_session(void);</a></li></ul></td>
<td><span style="color: rgb(23,43,77);">14673</span></td></tr>
<tr>
<td>proc_p_cap_pb</td>
<td>number</td>
<td>Набор запрещенных возможностей процесса (Bounding)</td>
<td>137438953471</td></tr>
<tr>
<td>proc_<span style="color: rgb(52,55,65);">p_</span>cap_pb_text</td>
<td><span style="color: rgb(23,43,77);">string</span></td>
<td>Список текстовых имён запрещенных возможностей процесса (Bounding), <span style="color: rgb(23,43,77);">разделённых &quot;|&quot;</span></td>
<td><span style="color: rgb(23,43,77);">CHOWN|NET_ADMIN</span></td></tr>
<tr>
<td>proc_<span style="color: rgb(52,55,65);">p_</span>cap_pe</td>
<td>number</td>
<td>Набор эффективных возможностей процесса (Effective)</td>
<td>137438953471</td></tr>
<tr>
<td>proc_<span style="color: rgb(52,55,65);">p_</span>cap_pe_text</td>
<td><span style="color: rgb(23,43,77);">string</span></td>
<td>Список текстовых имён эффективных возможностей процесса (Effective), <span style="color: rgb(23,43,77);">разделённых &quot;|&quot;</span></td>
<td><span style="color: rgb(23,43,77);">CHOWN|NET_ADMIN</span></td></tr>
<tr>
<td>proc_<span style="color: rgb(52,55,65);">p_</span>cap_pp</td>
<td>number</td>
<td>Набор разрешенных возможностей процесса (Permitted)</td>
<td>137438953471</td></tr>
<tr>
<td>proc_<span style="color: rgb(52,55,65);">p_</span>cap_pp_text</td>
<td><span style="color: rgb(23,43,77);">string</span></td>
<td>Список текстовых имён разрешенных возможностей процесса (Permitted), <span style="color: rgb(23,43,77);">разделённых &quot;|&quot;</span></td>
<td><span style="color: rgb(23,43,77);">CHOWN|NET_ADMIN</span></td></tr>
<tr>
<td>
<p><span style="color: rgb(52,55,65);">proc_p_cap_pi</span></p></td>
<td>
<p><span style="color: rgb(23,43,77);">number</span></p></td>
<td>
<p><span style="color: rgb(23,43,77);">Набор унаследованных возможностей процесса (Inheritable)</span></p></td>
<td>
<p><span style="color: rgb(23,43,77);">15732826</span></p></td></tr>
<tr>
<td>
<p><span style="color: rgb(52,55,65);">proc_p_cap_pi_text</span></p></td>
<td>
<p><span style="color: rgb(23,43,77);">string</span></p></td>
<td>
<p><span style="color: rgb(23,43,77);">Список текстовых имён унаследованных возможностей процесса (Inheritable), разделённых &quot;|&quot;</span></p></td>
<td>
<p><span style="color: rgb(23,43,77);">CHOWN|NET_ADMIN</span></p></td></tr>
<tr>
<td>
<p><span style="color: rgb(52,55,65);">proc_p_cap_pa</span></p></td>
<td>
<p><span style="color: rgb(23,43,77);">number</span></p></td>
<td>
<p><span style="color: rgb(23,43,77);">Набор возможностей окружающей среды процесса (Ambient)</span></p></td>
<td>
<p><span style="color: rgb(23,43,77);">15732826</span></p></td></tr>
<tr>
<td>
<p><span style="color: rgb(52,55,65);">proc_p_cap_pa_text</span></p></td>
<td>
<p><span style="color: rgb(23,43,77);">string</span></p></td>
<td>
<p><span style="color: rgb(23,43,77);">Список текстовых имён возможностей окружающей среды процесса (Ambient), разделённых &quot;|&quot;</span></p></td>
<td>
<p><span style="color: rgb(23,43,77);">CHOWN|NET_ADMIN</span></p></td></tr>
<tr>
<td>proc_p_file_yara_*</td>
<td><a href="#YaraProcessImageFields" rel="nofollow">YaraProcessImageFields</a></td>
<td><span style="color: rgb(23,43,77);">Набор полей, содержащих результаты yara-сканирования исполняемого файла родительского процесса. Добавляется только в том случае, если EDR-правило, на базе которого было сформировано соответствующее событие, вызывает yara-сканирование исполняемогой файла родителя</span></td>
<td><span style="color: rgb(23,43,77);"><br /></span></td></tr>
<tr>
<td>proc_p_yara_*</td>
<td><a href="#YaraProcessFields" rel="nofollow">YaraProcessFields</a></td>
<td><span style="color: rgb(23,43,77);">Набор полей, содержащих результаты yara-сканирования памяти родительского процесса. Добавляется только в том случае, если EDR-правило, на базе которого было сформировано соответствующее событие, вызывает yara-сканирование памяти родителя</span></td>
<td><span style="color: rgb(23,43,77);"><br /></span></td></tr></tbody></table>
<h2>ContainerFields</h2>
<p>Базовый набор атрибутов контейнера, внутри которого произошло событие или с которым ассоциирован процесс-инициатор действия. В настоящий момент данный набор полей заполняется только для <strong>Docker-контейнеров</strong>, другие системы <span style="color: rgb(23,43,77);">контейнеризации пока не поддерживаются для обогащения.</span>&nbsp;</p>
<p>Базовый набор добавляется в каждое событие, для которого удалось идентифицировать контейнер.</p>
<table class="fixed-width wrapped" style="width: 82.7063%;"><colgroup><col style="width: 13.1328%;" /><col style="width: 9.61115%;" /><col style="width: 38.3713%;" /><col style="width: 38.8848%;" /></colgroup>
<tbody>
<tr>
<th style="text-align: center;">
<p>Поле</p></th>
<th style="text-align: center;">
<p>Тип</p></th>
<th style="text-align: center;">
<p>Описание</p></th>
<th style="text-align: center;">
<p>Пример значения</p></th></tr>
<tr>
<td>
<p><span style="color: rgb(52,55,65);">container_id</span></p></td>
<td>
<p><span style="color: rgb(23,43,77);">string</span></p></td>
<td>
<p><span style="color: rgb(23,43,77);">ID контейнера, в котором произошло событие</span></p></td>
<td>
<p><span style="color: rgb(23,43,77);">34f0f42417f42c87c3d55109a88ce960f5f3a6e94319f679b8673087356fdee4</span></p></td></tr>
<tr>
<td>
<p><span style="color: rgb(52,55,65);">container_runtime</span></p></td>
<td>
<p><span style="color: rgb(23,43,77);">string</span></p></td>
<td>
<p><span style="color: rgb(23,43,77);">Название системы контейнеризации. Возможные значения:</span></p>
<ul>
<li><span style="color: rgb(23,43,77);">docker</span></li></ul></td>
<td>
<p><span style="color: rgb(23,43,77);">docker</span></p></td></tr>
<tr>
<td>
<p><span style="color: rgb(52,55,65);">container_name</span></p></td>
<td>
<p><span style="color: rgb(23,43,77);">string</span></p></td>
<td>
<p><span style="color: rgb(23,43,77);">Имя контейнера</span></p></td>
<td>
<p><span style="color: rgb(23,43,77);">gluetun-gluetun-1</span></p></td></tr>
<tr>
<td>
<p><span style="color: rgb(52,55,65);">container_img_name</span></p></td>
<td>
<p><span style="color: rgb(23,43,77);">string</span></p></td>
<td>
<p>Имя образа, использованного для создания контейнера</p></td>
<td>
<p>qmcgaw/gluetun</p></td></tr>
<tr>
<td>
<p><span style="color: rgb(52,55,65);">container_img_id</span></p></td>
<td>
<p><span style="color: rgb(23,43,77);">string</span></p></td>
<td>
<p><span style="color: rgb(23,43,77);">Уникальный идентификатор образа, использованного для создания контейнера</span></p></td>
<td>
<p><span style="color: rgb(23,43,77);"><span style="color: rgb(0,0,0);">sha256:4491a8c107be1fe432201ec82d43a02f9732777e8f64cf712c45f1b08319dcf6</span></span></p></td></tr>
<tr>
<td>
<p><span style="color: rgb(52,55,65);">container_start_time</span></p></td>
<td>
<p><span style="color: rgb(23,43,77);">string</span></p></td>
<td>
<p><span style="color: rgb(23,43,77);">Время старта контейнера в формате ISO8601 UTC</span></p></td>
<td>
<p><span style="color: rgb(23,43,77);">2021-04-30T07:00:15.935</span></p></td></tr>
<tr>
<td>
<p><span style="color: rgb(52,55,65);">container_attrib</span></p></td>
<td>
<p><span style="color: rgb(23,43,77);">string</span></p></td>
<td>
<p>Список&nbsp; атрибутов контейнера, разделенных символом &quot;|&quot;. Возможные значения атрибутов:</p>
<ul>
<li><span style="color: rgb(23,43,77);">Privileged - признак запуска контейнера в привилегированном режиме</span></li>
<li><span style="color: rgb(23,43,77);">OOMKillDisable - признак отключения OOM Killer (контейнер не будет убит при недостатке памяти в основной ОС)</span></li>
<li><span style="color: rgb(23,43,77);">ReadonlyRootFS - признак того, что корневая система контейнера смонтирована в режиме read-only</span></li>
<li><span style="color: rgb(23,43,77);">PublishAllPorts - признак того, что при запуске были &quot;опубликованы&quot; (published) все &quot;объявленные&quot; (exposed) контейнером порты (<a href="https://docs.docker.com/engine/reference/builder/#expose">https://docs.docker.com/engine/reference/builder/#expose</a>)</span></li>
<li><span style="color: rgb(23,43,77);">TTYConnected - признак того, что контейнер запущен с подключением к TTY</span></li></ul></td>
<td>
<p><span style="color: rgb(23,43,77);">Privileged|ReadonlyRootFS</span></p></td></tr>
<tr>
<td>
<p><span style="color: rgb(52,55,65);">container_labels</span></p></td>
<td>
<p><span style="color: rgb(23,43,77);">string</span></p></td>
<td>
<p><span style="color: rgb(23,43,77);">Список пар key=value, разделенных символом &quot;|&quot;, содержащий метки, присвоенные контейнеру системой контейнеризации</span></p></td>
<td>
<p><span style="color: rgb(23,43,77);">com.docker.compose.container-number=1|com.docker.compose.version=1.28.5</span></p></td></tr></tbody></table>
<h2>ContainerExtendedFields</h2>
<p>Расширенные набор атрибутов контейнера, внутри которого произошло событие или с которым ассоциирован процесс-инициатор действия, расширяющий базовый набор атрибутов (ContainerFields). В настоящий момент данный набор полей заполняется только для <strong>Docker-контейнеров</strong>, другие системы <span style="color: rgb(23,43,77);">контейнеризации пока не поддерживаются для обогащения.</span>&nbsp;</p>
<table class="fixed-width wrapped" style="width: 82.2209%;"><colgroup><col style="width: 12.6199%;" /><col style="width: 9.8155%;" /><col style="width: 38.524%;" /><col style="width: 38.893%;" /></colgroup>
<tbody>
<tr>
<th style="text-align: center;">
<p>Поле</p></th>
<th style="text-align: center;">
<p>Тип</p></th>
<th style="text-align: center;">
<p>Описание</p></th>
<th style="text-align: center;">
<p>Пример значения</p></th></tr>
<tr>
<td>
<p>container_crtime</p></td>
<td>
<p><span style="color: rgb(23,43,77);">string</span></p></td>
<td>
<p><span style="color: rgb(23,43,77);">Время создания контейнера в формате ISO8601. Может отличаться от <span style="color: rgb(52,55,65);">container_start_time</span>.</span></p></td>
<td>
<p>2021-05-20T14:05:44.516</p></td></tr>
<tr>
<td>
<p>container_cmdline</p></td>
<td>
<p><span style="color: rgb(23,43,77);">string</span></p></td>
<td>
<p>Полная командная строка, использованная для старта контейнера.</p>
<p>Ref: <a href="https://docs.docker.com/engine/reference/builder/#understand-how-cmd-and-entrypoint-interact">https://docs.docker.com/engine/reference/builder/#understand-how-cmd-and-entrypoint-interact</a>.</p></td>
<td>
<p>/app/entrypoint.sh --some --arg</p></td></tr>
<tr>
<td>
<p>container_env</p></td>
<td>
<p><span style="color: rgb(23,43,77);">string</span></p></td>
<td>
<p><span style="color: rgb(23,43,77);">Список переменных среды, заданных на старте контейнера, в формате key=value, разделенных символом &quot;|&quot;.</span></p></td>
<td>
<p>LANG=C.UTF-8|PYTHON_PIP_VERSION=21.0.1|DEBUG=1|ENV=DEV</p></td></tr>
<tr>
<td>
<p>container_user</p></td>
<td>
<p><span style="color: rgb(23,43,77);">string</span></p></td>
<td>
<p>Имя пользователя, из под которого производится запуск процессов в контейнере.</p>
<p>Ref: <a href="https://docs.docker.com/engine/reference/builder/#user">https://docs.docker.com/engine/reference/builder/#user</a>.</p></td>
<td>
<p>app</p></td></tr>
<tr>
<td>
<p>container_domain</p></td>
<td>
<p><span style="color: rgb(23,43,77);">string</span></p></td>
<td>
<p><span style="color: rgb(23,43,77);">Домен ОС внутри контейнера.</span></p></td>
<td>
<p>mydomain.local</p></td></tr>
<tr>
<td>
<p>container_hostname</p></td>
<td>
<p><span style="color: rgb(23,43,77);">string</span></p></td>
<td>
<p><span style="color: rgb(23,43,77);">Имя хоста внутри контейнера.</span></p></td>
<td>
<p>myhost</p></td></tr>
<tr>
<td>
<p>container_cgroup</p></td>
<td>
<p><span style="color: rgb(23,43,77);">string</span></p></td>
<td>
<p>Предопределенное имя группы (CGroup), используемой для контейнера.</p>
<p>По умолчанию CGroup формируется на основе ContainerID и в этом поле не отражается.</p></td>
<td>
<p>my_containers_cgroup</p></td></tr>
<tr>
<td>
<p>container_cap</p></td>
<td>
<p><span style="color: rgb(23,43,77);">string</span></p></td>
<td>
<p>Список kernel capabilities, присваеваемых контейнеру при старте, разделенных символом &quot;|&quot;.</p>
<p>Ref: <a href="https://man7.org/linux/man-pages/man7/capabilities.7.html">https://man7.org/linux/man-pages/man7/capabilities.7.html</a>.</p></td>
<td>
<p>NET_ADMIN|NET_RAW</p></td></tr>
<tr>
<td>
<p>container_secopts</p></td>
<td>
<p><span style="color: rgb(23,43,77);">string</span></p></td>
<td>
<p><span style="color: rgb(23,43,77);">Список меток для MLS систем (e.g. SELinux), присваеваемых запускаемому контейнеру, разделенных символом &quot;|&quot;.</span></p></td>
<td>
<p>label=user:USER|label=role:admin</p></td></tr>
<tr>
<td>
<p>container_ipaddr</p></td>
<td>
<p><span style="color: rgb(23,43,77);">string</span></p></td>
<td>
<p>Список IP адресов контейнера, разделенных символом &quot;|&quot;.</p>
<p>Не заполняется для остановленных контейнеров, которым был присвоен динамический IP.</p></td>
<td>
<p>100.17.0.6|192.168.42.37</p></td></tr>
<tr>
<td>
<p>container_ports</p></td>
<td>
<p><span style="color: rgb(23,43,77);">string</span></p></td>
<td>
<p><span style="color: rgb(23,43,77);">Список публикуемых контейнером портов в формате docker ps (hostIP:hostPort-&gt;containerPort/Protocol), разделенных символом &quot;|&quot;.</span></p></td>
<td>
<p>0.0.0.0:3333-&gt;3333/tcp|:::3333-&gt;3333/tcp|0.0.0.0:5555-&gt;6666/tcp|:::5555-&gt;6666/tcp</p></td></tr>
<tr>
<td>
<p>container_mounts</p></td>
<td>
<p><span style="color: rgb(23,43,77);">string</span></p></td>
<td>
<p><span style="color: rgb(23,43,77);">Список внешних директорий, доступных контейнеру в формате source:destination:mode, разделенных символом &quot;|&quot;.</span></p></td>
<td>
<p>/var/lib/docker/volumes/testdir-storage/<a>_data:/var/lib/centos:rw</a></p></td></tr></tbody></table>
<h2>FileFields</h2>
<p>Набор атрибутов файлового объекта. Описывает объект файловой системы, ассоциированный с событием.</p>
<table class="fixed-width wrapped" style="width: 77.852%;"><colgroup><col style="width: 14.3414%;" /><col style="width: 10.3664%;" /><col style="width: 33.6711%;" /><col style="width: 41.5432%;" /></colgroup>
<tbody>
<tr>
<th style="text-align: center;">
<p>Поле</p></th>
<th style="text-align: center;">
<p>Тип</p></th>
<th style="text-align: center;">
<p>Описание</p></th>
<th style="text-align: center;">
<p>Пример значения</p></th></tr>
<tr>
<td>file_path</td>
<td><span style="color: rgb(23,43,77);">string</span></td>
<td><span style="color: rgb(23,43,77);">Абсолютный путь к файловому объекту.</span></td>
<td style="text-align: inherit;">/etc/passwd</td></tr>
<tr>
<td>file_md5</td>
<td><span style="color: rgb(23,43,77);">string</span></td>
<td><span style="color: rgb(23,43,77);">MD5 хэш от содержимого файлового объекта</span></td>
<td style="text-align: inherit;"><span style="color: rgb(23,43,77);">560805BF433D19B26DF1DAC613F91FB0</span></td></tr>
<tr>
<td>file_sha1</td>
<td><span style="color: rgb(23,43,77);">string</span></td>
<td><span style="color: rgb(23,43,77);">SHA1 хэш от содержимого файлового объекта</span></td>
<td style="text-align: inherit;"><span style="color: rgb(23,43,77);">3E592FDE7C42570703B6EA7131A5C53FC9914EBB</span></td></tr>
<tr>
<td>file_sha256</td>
<td><span style="color: rgb(23,43,77);">string</span></td>
<td><span style="color: rgb(23,43,77);">SHA256 хэш от содержимого файлового объекта</span></td>
<td style="text-align: inherit;"><span style="color: rgb(23,43,77);">FBB697B0937A11AD6B44771D63B8DB9ABC1BEC8DEF213587B1DB70FF233E3E2D</span></td></tr>
<tr>
<td>file_magic</td>
<td>
<p style="text-align: left;"><span style="color: rgb(23,43,77);">string</span></p></td>
<td>
<p style="text-align: left;">Часть содержимого файлового объекта в формате<span>&nbsp;</span><strong>hex string</strong>. Размер вычитываемого содержимого конфигурируется параметром<span>&nbsp;</span><code>magic<span style="color: rgb(23,43,77);text-decoration: none;">Size в конфигурационном файле EDR</span></code>.</p>
<p style="text-align: left;"><span>Заполняется только в случае, если это применимо к данному типу объекта.</span></p></td>
<td style="text-align: inherit;"><span style="color: rgb(23,43,77);">7F454C460002</span></td></tr>
<tr>
<td>file_data</td>
<td>
<p><span style="color: rgb(23,43,77);">string</span></p></td>
<td>
<p>Часть содержимого файлового объекта в формате ASCII-escaped string. Размер вычитываемого содержимого конфигурируется параметром contentSize <code><span style="color: rgb(23,43,77);text-decoration: none;">в конфигурационном файле EDR</span></code>.</p>
<p>Заполняется только в случае, если это применимо к данному типу объекта.</p></td>
<td style="text-align: inherit;"><span style="color: rgb(23,43,77);">\x7fELF\x02</span></td></tr>
<tr>
<td>file_size</td>
<td><span style="color: rgb(23,43,77);">number</span></td>
<td>Размер <span style="color: rgb(23,43,77);">файла</span></td>
<td>571</td></tr>
<tr>
<td>file_type</td>
<td><span style="color: rgb(23,43,77);">string</span></td>
<td><span style="color: rgb(23,43,77);">Тип файлового объекта.</span> Возможные значения:
<ul style="text-align: left;">
<li><code>File</code>,</li>
<li><code>Directory</code>,&nbsp;</li>
<li><code>Link</code>,</li>
<li><code>Socket</code>,&nbsp;</li>
<li><code>Pipe</code>,</li>
<li><code>Block Device</code>,</li>
<li><code>Character Device</code>.</li></ul></td>
<td>File</td></tr>
<tr>
<td>file_owner_id</td>
<td><span style="color: rgb(23,43,77);">number</span></td>
<td>Идентификатор пользователя-владельца файлового объекта</td>
<td>1009</td></tr>
<tr>
<td>file_owner_name</td>
<td><span style="color: rgb(23,43,77);">string</span></td>
<td>Имя пользователя-владельца файлового объекта</td>
<td>testuser</td></tr>
<tr>
<td>file_group_id</td>
<td><span style="color: rgb(23,43,77);">number</span></td>
<td>Идентификатор группы файлового объекта</td>
<td>1010</td></tr>
<tr>
<td>file_group_name</td>
<td><span style="color: rgb(23,43,77);">string</span></td>
<td>Имя группы файлового объекта</td>
<td>testuser</td></tr>
<tr>
<td>file_ace_mask</td>
<td><span style="color: rgb(23,43,77);"><span style="color: rgb(23,43,77);text-decoration: none;">string</span></span></td>
<td><span style="color: rgb(23,43,77);">Маска атрибутов файлового объекта в формате unix extended file mode (e.g. &quot;0100664&quot;).</span></td>
<td>0100600</td></tr>
<tr>
<td>file_atime</td>
<td><span style="color: rgb(23,43,77);">string</span></td>
<td><span style="color: rgb(23,43,77);">Время последнего доступа к файловому объекту в формате<span>&nbsp;</span></span><code style="text-align: left;">ISO8601</code><span style="color: rgb(23,43,77);">.</span></td>
<td>2023-10-02T22:03:39.987</td></tr>
<tr>
<td>file_mtime</td>
<td><span style="color: rgb(23,43,77);">string</span></td>
<td><span style="color: rgb(23,43,77);">Время последнего изменения файлового объекта в формате<span>&nbsp;</span></span><code style="text-align: left;">ISO8601</code><span style="color: rgb(23,43,77);">.</span></td>
<td>2023-10-02T12:39:50.500</td></tr>
<tr>
<td>file_crtime</td>
<td>
<p style="text-align: left;"><span style="color: rgb(23,43,77);">string</span></p></td>
<td>
<p style="text-align: left;"><span style="color: rgb(23,43,77);">Время создания файлового объекта в формате<span>&nbsp;</span></span><code style="text-align: left;">ISO8601</code><span style="color: rgb(23,43,77);">. </span>Досутпно с Linux<span>&nbsp;</span><span style="color: rgb(48,48,48);text-decoration: none;">4.11+ (<a class="external-link" href="https://man7.org/linux/man-pages/man2/statx.2.html#VERSIONS">ref</a>).</span></p></td>
<td>2023-10-02T12:39:50.500</td></tr>
<tr>
<td>file_age</td>
<td><span style="color: rgb(23,43,77);">number</span></td>
<td>Возраст <span style="color: rgb(23,43,77);">файлового объекта</span><span style="color: rgb(23,43,77);"> - количество секунд с момента создания файлового объекта до формирования события</span></td>
<td>9100</td></tr>
<tr>
<td>file_mage</td>
<td><span style="color: rgb(23,43,77);">number</span></td>
<td><span style="color: rgb(23,43,77);">Количество секунд с момента последнего изменения файлового объекта, до формирования события</span></td>
<td>1200</td></tr>
<tr>
<td>file_inode</td>
<td><span style="color: rgb(23,43,77);">number</span></td>
<td><span style="color: rgb(23,43,77);">Номер<span>&nbsp;</span></span><code style="text-align: left;">inode</code><span style="color: rgb(23,43,77);">, однозначно идентифицирующий данный объект файловой системы.</span></td>
<td>2129778</td></tr>
<tr>
<td>file_inode_flags</td>
<td>
<p style="text-align: left;"><span style="color: rgb(23,43,77);">string</span></p></td>
<td>
<p style="text-align: left;"><code>Inode</code>-флаги, присвоенные данному объекту файловой системы в формате аналогичном утилите<span>&nbsp;</span><code>lstattr</code>.</p>
<p style="text-align: left;">Подробнее см&nbsp;<code><a class="external-link" href="https://man7.org/linux/man-pages/man1/chattr.1.html#DESCRIPTION">$ man 7 chattr</a></code>.</p></td>
<td><span style="color: rgb(23,43,77);">-----------I--e-----</span></td></tr>
<tr>
<td>file_nlink</td>
<td><span style="color: rgb(23,43,77);">number</span></td>
<td><span style="color: rgb(23,43,77);">Количество жестких ссылок (</span><em style="text-align: left;">hard links</em><span style="color: rgb(23,43,77);">) на данный файл (количество других объектов в системе с тем же значением<span>&nbsp;</span></span><code style="text-align: left;">inode</code><span style="color: rgb(23,43,77);">).</span></td>
<td>1</td></tr>
<tr>
<td>file_tgt_path</td>
<td>
<p style="text-align: left;"><span style="color: rgb(23,43,77);">string</span></p></td>
<td>
<p style="text-align: left;">Путь, на который указывает символическая ссылка. Заполняется только в случае, если файловый объект является символической ссылкой.</p></td>
<td>/etc/some/file</td></tr>
<tr>
<td>file_tgt_ace_mask</td>
<td>
<p style="text-align: left;"><span style="color: rgb(23,43,77);text-decoration: none;"><span style="color: rgb(23,43,77);">string</span></span></p></td>
<td>
<p style="text-align: left;"><span style="color: rgb(23,43,77);text-decoration: none;">Маска атрибутов файлового объекта</span>, на который указывает символическая ссылка,<span>&nbsp;</span><span style="color: rgb(23,43,77);text-decoration: none;">в формате unix extended file mode</span>.</p>
<p style="text-align: left;">Заполняется только в случае, если файловый объект является символической ссылкой.</p></td>
<td>0100600</td></tr>
<tr>
<td>file_tgt_size</td>
<td><span style="color: rgb(23,43,77);">number</span></td>
<td><span style="color: rgb(23,43,77);">Размер файлового объекта, на который указывает символическая ссылка в байтах.</span></td>
<td>571</td></tr>
<tr>
<td>file_app_productname</td>
<td>
<p><span style="color: rgb(23,43,77);">string</span></p></td>
<td>
<p>Имя пакета, к которому принадлежит файл. &quot;NOT FOUND&quot; если файл не принадлежит никакому из установленных пакетов.&nbsp;</p>
<p>В случае, если инвентаризация установленных пакетов в системе еще не проводилась данной версией агентом, поле будет принимать значение DATA UNAVAILABLE до выполнения агентом первой успешной инвентаризации установленных пакетов.</p></td>
<td>dictionaries-common</td></tr>
<tr>
<td>file_app_version</td>
<td><span style="color: rgb(23,43,77);">string</span></td>
<td><span style="color: rgb(23,43,77);">Версия пакета, к которому принадлежит файл.</span></td>
<td>1.28.4</td></tr>
<tr>
<td>file_app_md5</td>
<td><span style="color: rgb(23,43,77);">string</span></td>
<td><span style="color: rgb(23,43,77);">MD5-хэш файла, хранящийся в БД менеджера пакетов, если доступен</span></td>
<td><span style="color: rgb(23,43,77);">560805BF433D19B26DF1DAC613F91FB0</span></td></tr>
<tr>
<td>file_app_sha1</td>
<td><span style="color: rgb(23,43,77);">string</span></td>
<td><span style="color: rgb(23,43,77);">SHA1-хэш файла, хранящийся в БД менеджера пакетов, если доступен</span></td>
<td><span style="color: rgb(23,43,77);">3E592FDE7C42570703B6EA7131A5C53FC9914EBB</span></td></tr>
<tr>
<td>file_app_sha256</td>
<td><span style="color: rgb(23,43,77);">string</span></td>
<td><span style="color: rgb(23,43,77);">SHA256-хэш файла, хранящийся в БД менеджера пакетов, если доступен</span></td>
<td><span style="color: rgb(23,43,77);">FBB697B0937A11AD6B44771D63B8DB9ABC1BEC8DEF213587B1DB70FF233E3E2D</span></td></tr>
<tr>
<td>file_iscorrupted</td>
<td><span style="color: rgb(23,43,77);">bool</span></td>
<td><span style="color: rgb(23,43,77);">Файл повреждён, действительная хэш файла отличатеся от хэша, хранящегося в БД менеджера пакетов (например, file_md5 != file_app_md5)</span></td>
<td><span style="color: rgb(23,43,77);">false</span></td></tr>
<tr>
<td>file_yara_*</td>
<td><a href="#YaraFileFields" rel="nofollow">YaraFileFields</a></td>
<td><span style="color: rgb(23,43,77);">Набор полей, содержащих результаты yara-сканирования файла. Добавляется только в том случае, если EDR-правило, на базе которого было сформировано соответствующее событие, вызывает yara-сканирование файлового объекта</span></td>
<td><span style="color: rgb(23,43,77);"><br /></span></td></tr></tbody></table>
<h2>DirectoryFields</h2>
<p>Данный набор полей описывает директорию, в которой располагается файловый объект, ассоциированный с событием. Набор добавляется в некоторые события в случае если файловый объект, ассоциированный с событием, отсутствует в систему - в этом случае наличие в событии атрибутов директории&nbsp; позволяет выявлять потенциальные вектора повышения привилегий. Например, в cron пользователя root прописан запуск некоторого файла, который уже отсутствует в системе, однако каталог, в котором он должен был располагаться, присутствует и при этом доступен на запись непривилегированным пользователям - в этом случае нерпивилегированный пользователь может создать в каталоге исполняемый файл под именем, которое прописано в cron пользователя root, что даёт возможность непривилегированному пользователю выполнять произвольный код с правами root.</p>
<table class="fixed-width wrapped" style="width: 77.7912%;"><colgroup><col style="width: 14.9766%;" /><col style="width: 8.34631%;" /><col style="width: 35.9594%;" /><col style="width: 40.6396%;" /></colgroup>
<tbody>
<tr>
<th style="text-align: center;">
<p>Поле</p></th>
<th style="text-align: center;">
<p>Тип</p></th>
<th style="text-align: center;">
<p>Описание</p></th>
<th style="text-align: center;">
<p>Пример значения</p></th></tr>
<tr>
<td>file_dir</td>
<td><span style="color: rgb(23,43,77);"><span style="color: rgb(23,43,77);text-decoration: none;">string</span></span></td>
<td><span style="color: rgb(23,43,77);">Абсолютный путь к директории</span></td>
<td style="text-align: inherit;">/etc/folder</td></tr>
<tr>
<td>file_dir_owner_id</td>
<td><span style="color: rgb(23,43,77);">number</span></td>
<td>Идентификатор пользователя-владельца <span style="color: rgb(23,43,77);">директории</span></td>
<td>1009</td></tr>
<tr>
<td>file_dir_owner_name</td>
<td><span style="color: rgb(23,43,77);text-decoration: none;"><span style="color: rgb(23,43,77);">string</span></span></td>
<td>Имя пользователя-владельца <span style="color: rgb(23,43,77);">директории</span></td>
<td>testuser</td></tr>
<tr>
<td>file_dir_group_id</td>
<td><span style="color: rgb(23,43,77);">number</span></td>
<td>Идентификатор группы <span style="color: rgb(23,43,77);">директории</span></td>
<td>1010</td></tr>
<tr>
<td>file_dir_group_name</td>
<td><span style="color: rgb(23,43,77);text-decoration: none;"><span style="color: rgb(23,43,77);">string</span></span></td>
<td>Имя группы <span style="color: rgb(23,43,77);">директории</span></td>
<td>testuser</td></tr>
<tr>
<td>file_dir_ace_mask</td>
<td><span style="color: rgb(23,43,77);text-decoration: none;"><span style="color: rgb(23,43,77);">string</span></span></td>
<td>Маска атрибутов директории в формате unix extended file mode.</td>
<td>0100600</td></tr></tbody></table>
<h2 class="auto-cursor-target">NetworkConnectionFields</h2>
<p>Набор полей, описывающих сетевое подключение, ассоциированное с событием.</p>
<table class="fixed-width wrapped" style="width: 77.9733%;"><colgroup><col style="width: 14.8638%;" /><col style="width: 9.02723%;" /><col style="width: 36.0312%;" /><col style="width: 40.0%;" /></colgroup>
<tbody>
<tr>
<th style="text-align: center;">
<p>Поле</p></th>
<th style="text-align: center;">
<p>Тип</p></th>
<th style="text-align: center;">
<p>Описание</p></th>
<th style="text-align: center;">
<p>Пример значения</p></th></tr>
<tr>
<td>
<p>net_is_ipv6</p></td>
<td>bool</td>
<td>Признак того, что подключение производится с использованием IPv6</td>
<td>false</td></tr>
<tr>
<td>
<p>net_proto</p></td>
<td>
<p style="text-align: left;">string</p></td>
<td>
<p style="text-align: left;">Сетевой протокол, соответствующий сетевому подключению.</p>
<p style="text-align: left;">Возможные значения:</p>
<ul style="text-align: left;">
<li>
<p><code>TCP</code></p></li>
<li>
<p><code>UDP</code></p></li>
<li>
<p><code>ICMP</code></p></li>
<li>
<p><code>ICMPv6</code></p></li></ul></td>
<td>
<p>TCP</p></td></tr>
<tr>
<td>
<p>net_conn_direction</p></td>
<td>
<p>string</p></td>
<td>
<p>Направление сетевого подключения. Возможные значения:</p>
<ul>
<li>Inbound,</li>
<li>Outbound.</li></ul>
<p>В событии NetworkConnectionInfo принимает значение Inbound, если и только если в системе присутствует открытый порт (в терминах, аналогичных событию NetworkPortOpenInfo), с которым совпадает одна из сторон подключения (данная сторона будет считаться Destination адресом). Во всех остальных случаях в событии NetworkConnectionInfo поле принимает значение Outbound.</p></td>
<td>
<p>Outbound</p></td></tr>
<tr>
<td>
<p>net_src_ipv4</p></td>
<td>
<p>string</p></td>
<td>
<p>IPv4 источника сетевого подключения</p></td>
<td>
<p>10.3.132.73</p></td></tr>
<tr>
<td>
<p>net_src_ipv6</p></td>
<td>
<p>string</p></td>
<td>
<p>IPv4 источника сетевого подключения</p></td>
<td>
<p>fe80::ecee:eeff:feee:eeee</p></td></tr>
<tr>
<td>
<p>net_src_hostname</p></td>
<td>
<p>string</p></td>
<td>
<p>Hostname источника сетевого подключения.</p>
<p>Получается при помощи обратного разрешения net_src_ipv4 или net_src_ipv6</p></td>
<td>
<p><a href="http://msk03-kubernetes-lb-lab-01.soc.com">msk03-kubernetes-lb-lab-01.soc.com</a></p></td></tr>
<tr>
<td>
<p>net_src_port</p></td>
<td>
<p>number</p></td>
<td>
<p>Порт источника сетевого подключения.</p>
<p>В событиях мониторинга заполняется только для TCP И UDP подключений в случае, если агрегация соединений отключена.</p></td>
<td>
<p>22</p></td></tr>
<tr>
<td>
<p>net_dst_ipv4</p></td>
<td>
<p><span style="color: rgb(23,43,77);">string</span></p></td>
<td>
<p><span style="color: rgb(23,43,77);">IPv4 назначения сетевого подключения</span></p></td>
<td>
<p>10.3.132.73</p></td></tr>
<tr>
<td>
<p>net_dst_ipv6</p></td>
<td>
<p><span style="color: rgb(23,43,77);">string</span></p></td>
<td>
<p><span style="color: rgb(23,43,77);">IPv6 назначения сетевого подключения</span></p></td>
<td>
<p>fe80::ecee:eeff:feee:eeee</p></td></tr>
<tr>
<td>
<p>net_dst_hostname</p></td>
<td>
<p>string</p></td>
<td>
<p>Hostname назначения сетевого подключения.</p>
<p>Получается при помощи обратного разрешения net_dst_ipv4 или net_dst_ipv6</p></td>
<td>
<p>msk03-kubernetes-master-lab-03</p></td></tr>
<tr>
<td>
<p>net_dst_port</p></td>
<td>
<p>number</p></td>
<td>
<p>Порт назначения сетевого подключения.</p>
<p>Заполняется только для TCP И UDP подключений.</p></td>
<td>
<p>80</p></td></tr>
<tr>
<td>
<p><code>net_icmp_type</code></p></td>
<td>
<p>number</p></td>
<td>
<p>Тип первого пакета в ICMP подключении (ICMP.Type &lt;&lt; 8 | ICMP.Code).</p>
<p>Заполняется только для ICMP подключений</p></td>
<td>
<p>2048</p></td></tr>
<tr>
<td>
<p>net_conn_community_id</p></td>
<td>
<p>string</p></td>
<td>
<p>Значение Community ID для описываемого подключения в виде hex-строки в верхнем регистре.</p>
<p>Ref: <a href="https://github.com/corelight/community-id-spec">https://github.com/corelight/community-id-spec</a>.</p></td>
<td>
<p>644BCC5DC7607FFA9BB746DF18692FA79340BC2E</p></td></tr></tbody></table>
<h2><span style="color: rgb(23,43,77);">UserFields</span></h2>
<p><span style="color: rgb(23,43,77);">Набор полей, описывающих учётную запись пользователя. Не все атрибуты пользователя могут быть доступны на момент формирования события. В таком случае соответствующие поля могут быть не заполнены.</span></p>
<table class="fixed-width wrapped" style="width: 78.398%;"><colgroup><col style="width: 14.4737%;" /><col style="width: 9.21052%;" /><col style="width: 35.3715%;" /><col style="width: 40.9443%;" /></colgroup>
<tbody>
<tr>
<th style="text-align: center;">
<p>Поле</p></th>
<th style="text-align: center;">
<p>Тип</p></th>
<th style="text-align: center;">
<p>Описание</p></th>
<th style="text-align: center;">
<p>Пример значения</p></th></tr>
<tr>
<td>usr_tgt_name</td>
<td>string</td>
<td>Имя пользователя</td>
<td>testuser</td></tr>
<tr>
<td>usr_tgt_id</td>
<td><span style="color: rgb(23,43,77);">number</span></td>
<td>Идентификатор пользователя</td>
<td>1016</td></tr>
<tr>
<td>usr_tgt_group_id</td>
<td><span style="color: rgb(23,43,77);">number</span></td>
<td><span style="color: rgb(23,43,77);">ID основной группы пользователя</span></td>
<td>1017</td></tr>
<tr>
<td>usr_tgt_group_name</td>
<td><span style="color: rgb(23,43,77);">string</span></td>
<td><span style="color: rgb(23,43,77);">Имя основной группы пользователя</span></td>
<td>testuser</td></tr>
<tr>
<td>usr_tgt_groups</td>
<td><span style="color: rgb(23,43,77);">string</span></td>
<td><span style="color: rgb(23,43,77);">Список всех групп, в которых состоит пользователь в формате<span>&nbsp;</span></span><code style="text-align: left;">id(name)(,id2(name2))*</code><span style="color: rgb(23,43,77);">.</span></td>
<td>1017(testuser),1004(admin)</td></tr>
<tr>
<td>usr_tgt_expire</td>
<td><span style="color: rgb(23,43,77);">string</span></td>
<td><span style="color: rgb(23,43,77);">Срок действия аккаунта (дата, после которой аккаунт считается заблокированным, в формате<span>&nbsp;</span></span><code style="text-align: left;">ГГГГ-ММ-ДД</code><span style="color: rgb(23,43,77);">)</span></td>
<td><span style="color: rgb(23,43,77);">2022-01-23</span></td></tr>
<tr>
<td>usr_tgt_attrib</td>
<td>
<p style="text-align: left;"><span style="color: rgb(23,43,77);text-decoration: none;">string</span></p></td>
<td>
<p style="text-align: left;"><span style="color: rgb(23,43,77);text-decoration: none;">Список атрибутов пользователя, разделенных символом<span>&nbsp;</span><span style="color: rgb(23,43,77);">&quot;</span><code style="text-align: left;">|</code><span style="color: rgb(23,43,77);">&quot;.</span></span></p>
<p style="text-align: left;"><span style="color: rgb(23,43,77);text-decoration: none;">Список возможных атрибутов:</span></p>
<ul style="text-decoration: none;text-align: left;">
<li><code>EmptyPassword</code><span>&nbsp;</span>&ndash; для пользователя разрешена аутентификация без ввода пароля;</li>
<li><code>BlockedPassword</code><span>&nbsp;</span>&ndash; пароль пользователя заблокирован и не может быть использован для аутентификации.</li></ul></td>
<td style="text-align: inherit;">&nbsp;BlockedPassword</td></tr>
<tr>
<td>usr_tgt_description</td>
<td><span style="color: rgb(23,43,77);">string</span></td>
<td><span style="color: rgb(23,43,77);">Дополнительная информация о пользователе (GECOS)</span></td>
<td style="text-align: inherit;">
<p><span style="color: rgb(23,43,77);">Ivan Ivanov,203,,,Comment</span></p></td></tr>
<tr>
<td>usr_tgt_shell</td>
<td><span style="color: rgb(23,43,77);">string</span></td>
<td><span style="color: rgb(23,43,77);">Командная оболочка по умолчанию для данного пользователя</span></td>
<td style="text-align: inherit;">&nbsp;/bin/bash</td></tr>
<tr>
<td>usr_tgt_home_dir</td>
<td><span style="color: rgb(23,43,77);">string</span></td>
<td><span style="color: rgb(23,43,77);">Домашняя директория пользователя</span></td>
<td>/home/testuser</td></tr>
<tr>
<td>usr_tgt_home_dir_exists</td>
<td>bool</td>
<td>Существует ли в файловой системе д<span style="color: rgb(23,43,77);">омашняя директория пользователя, указанная в usr_tgt_home_dir (true/false)</span></td>
<td>true</td></tr>
<tr>
<td>usr_tgt_age</td>
<td><span style="color: rgb(23,43,77);">number</span></td>
<td>Потенциальный возраст учётной записи пользователя, полученный путём вычисления количества секунд с даты создания домашнего каталога пользователя, путь к которому указан в usr_tgt_home_dir</td>
<td>120</td></tr>
<tr>
<td>usr_tgt_pwd_age_max</td>
<td><span style="color: rgb(23,43,77);">number</span></td>
<td>Максимальное время жизни пароля - к<span style="color: rgb(23,43,77);">оличество дней с даты последнего изменения пароля (<span>usr_tgt_pwd_last_set)</span></span><span style="color: rgb(23,43,77);">, по истечении которых пользователь будет обязан сменить пароль в момент входа в систему.</span></td>
<td>99999</td></tr>
<tr>
<td>usr_tgt_pwd_age_min</td>
<td><span style="color: rgb(23,43,77);">number</span></td>
<td>Минимальное время жизни пароля - к<span style="color: rgb(23,43,77);">оличество дней с даты последнего изменения пароля (<span>usr_tgt_pwd_last_set)</span></span><span style="color: rgb(23,43,77);">, в течение которых пользователь не имеет возможности менять пароль.</span></td>
<td>0</td></tr>
<tr>
<td>usr_tgt_pwd_age_warn</td>
<td><span style="color: rgb(23,43,77);">number</span></td>
<td><span style="color: rgb(23,43,77);">Количество дней с даты последнего изменения пароля (<span>usr_tgt_pwd_last_set)</span></span><span style="color: rgb(23,43,77);">, по истечении которых пользователь будет предупрежден о скором истечении пароля.</span></td>
<td>0</td></tr>
<tr>
<td>usr_tgt_pwd_fingerprint</td>
<td>
<p style="text-align: left;"><span>string</span></p></td>
<td>
<p style="text-align: left;"><span>MD5 хеш дескриптора пароля (алгоритм + соль + хеш) из&nbsp;</span><code>/etc/shadow</code>.</p>
<p style="text-align: left;">Цель данного поля &ndash; поиск идентичных паролей у разных пользователей. Передача самого хеша пароля из<span>&nbsp;</span><code>/etc/shadow</code>&nbsp;считается небезопасной, потому вместо него используется хешированное значение.</p></td>
<td>DB89A1A20E53AD14193ABFE3B42B4B25</td></tr>
<tr>
<td>usr_tgt_pwd_hash_algo</td>
<td><span style="color: rgb(23,43,77);">string</span></td>
<td><span style="color: rgb(23,43,77);">Алгоритм хеша пароля, хранящегося в<span>&nbsp;</span></span><code style="text-align: left;">/etc/shadow</code></td>
<td>SHA-512</td></tr>
<tr>
<td>usr_tgt_pwd_last_set</td>
<td>
<p style="text-align: left;"><span>string</span></p></td>
<td>
<p style="text-align: left;"><span>Дата последнего изменения пароля в формате&nbsp;<code>ГГГГ-ММ-ДД</code>.</span></p>
<p style="text-align: left;"><span>Третье поле файла /etc/shadow. </span>Отражает либо дату фактического изменения пароля (passwd), либо установленный для пользователя последний день смены пароля в формате ГГГГ-ММ-ДД (chage -d).</p></td>
<td>2023-10-02</td></tr>
<tr>
<td>usr_tgt_pwd_age</td>
<td>
<p style="text-align: left;"><span><span style="color: rgb(23,43,77);">number</span></span></p></td>
<td>
<p style="text-align: left;"><span><span style="color: rgb(23,43,77);">Количество дней, прошедших c момента usr_tgt_pwd_last_set</span></span></p></td>
<td>100</td></tr>
<tr>
<td>usr_tgt_pwd_inact</td>
<td><span style="color: rgb(23,43,77);">number</span></td>
<td><span style="color: rgb(23,43,77);">Количество дней с момента истечения срока действия пароля пользователя (usr_tgt_pwd_last_set </span><span style="color: rgb(23,43,77);">+ usr_tgt_pwd_age_max</span><span style="color: rgb(23,43,77);">)</span><span style="color: rgb(23,43,77);">, по истечении которых учетная запись пользователя будет деактивирована (смена пароля будет возможна только с помощью системного администратора).</span></td>
<td>-1</td></tr></tbody></table>
<h2><span style="color: rgb(23,43,77);">SSHAuthFields</span></h2>
<p style="text-align: left;">Набор полей, описывающих параметры SSH аутентификации.&nbsp;Присутствует только в случае, если пользовательская сессия, ассоциированная с событием, создана в результате подключения по SSH.</p>
<table class="fixed-width wrapped" style="width: 77.9459%;"><colgroup><col style="width: 14.3003%;" /><col style="width: 9.34628%;" /><col style="width: 34.7804%;" /><col style="width: 41.5219%;" /></colgroup>
<tbody>
<tr>
<th style="text-align: center;">
<p>Поле</p></th>
<th style="text-align: center;">
<p>Тип</p></th>
<th style="text-align: center;">
<p>Описание</p></th>
<th style="text-align: center;">
<p>Пример значения</p></th></tr>
<tr>
<td><span style="color: rgb(52,55,65);">auth_type</span></td>
<td>
<p style="text-align: left;"><span style="color: rgb(23,43,77);text-decoration: none;"><span style="color: rgb(23,43,77);">string</span></span></p></td>
<td>
<p style="text-align: left;"><span style="color: rgb(23,43,77);text-decoration: none;">Тип использовавшейся SSH аутентификации.</span></p>
<p style="text-align: left;"><span style="color: rgb(23,43,77);text-decoration: none;">Возможные значения:</span></p>
<ul style="text-align: left;">
<li><code><span style="color: rgb(51,51,51);text-decoration: none;"><span class="line" style="text-decoration: none;" lang="go"><span class="s">Password</span></span></span></code><span style="color: rgb(51,51,51);text-decoration: none;"><span class="line" style="text-decoration: none;" lang="go"><span class="s">,</span></span></span></li>
<li><code><span style="color: rgb(51,51,51);text-decoration: none;"><span class="line" style="text-decoration: none;" lang="go"><span class="s">PublicKey</span></span></span></code><span style="color: rgb(51,51,51);text-decoration: none;"><span class="line" style="text-decoration: none;" lang="go"><span class="s">.</span></span></span></li></ul>
<p style="text-align: left;">Заполняется только в случае, если пользовательская сессия создана в результате подключения по SSH.</p></td>
<td><span style="color: rgb(0,0,0);">PublicKey</span></td></tr>
<tr>
<td><span style="color: rgb(52,55,65);">auth_key_algo</span></td>
<td>
<p style="text-align: left;"><span style="color: rgb(23,43,77);text-decoration: none;"><span style="color: rgb(23,43,77);">string</span></span></p></td>
<td>
<p style="text-align: left;"><span style="color: rgb(23,43,77);text-decoration: none;">Алгоритм (тип) использовавшегося для аутентификации SSH ключа.</span></p>
<p style="text-align: left;"><span style="color: rgb(23,43,77);text-decoration: none;">Заполняется только в случае, если пользовательская сессия создана в результате подключения по SSH с аутентификацией при помощи ключевой пары.</span></p></td>
<td><span style="color: rgb(23,43,77);">ecdsa-sha2-nistp521</span></td></tr>
<tr>
<td><span style="color: rgb(52,55,65);">auth_key_fingerprint</span></td>
<td>
<p style="text-align: left;"><span style="color: rgb(23,43,77);text-decoration: none;"><span style="color: rgb(23,43,77);">string</span></span></p></td>
<td>
<p style="text-align: left;"><span style="color: rgb(23,43,77);text-decoration: none;">Отпечаток открытого ключа, использовавшегося для аутентификации пользовательской сессии по SSH в</span><span style="color: rgb(23,43,77);text-decoration: none;">&nbsp;формате аналогичном<span>&nbsp;</span><code>auth.log</code>&nbsp;:<span>&nbsp;</span><code>&quot;SHA256:&quot;base64(sha256(key.pub)</code>.</span></p>
<p style="text-align: left;">Ref:</p>
<ul style="text-decoration: none;text-align: left;">
<li><code>ssh-keygen -lf /path/to/key.pub</code>,</li>
<li><a href="https://superuser.com/questions/421997/what-is-a-ssh-key-fingerprint-and-how-is-it-generated" class="external-link">https://superuser.com/questions/421997/what-is-a-ssh-key-fingerprint-and-how-is-it-generated</a>,</li>
<li><a style="text-decoration: none;" href="https://www.openssh.com/txt/release-6.8" class="external-link">https://www.openssh.com/txt/release-6.8</a>,</li>
<li><a style="text-decoration: none;" class="external-link" href="https://tools.ietf.org/html/rfc4648#section-3.2">https://tools.ietf.org/html/rfc4648#section-3.2</a><span>&nbsp;</span>(unpadded base64 encoding).</li></ul>
<p style="text-align: left;"><span style="color: rgb(23,43,77);text-decoration: none;">Заполняется только в случае, если пользовательская сессия создана в результате подключения по SSH с аутентификацией при помощи ключевой пары.</span></p></td>
<td><span style="color: rgb(0,0,0);">SHA256:ppefeEqfgJ2fsq6g+w8nT8CWRSPt8ketXMFYrxbbgGc</span></td></tr>
<tr>
<td><span style="color: rgb(52,55,65);">auth_key_length</span></td>
<td>
<p style="text-align: left;"><span style="color: rgb(23,43,77);">number</span></p></td>
<td>
<p style="text-align: left;">Длина (в битах) криптографического ключа,<span>&nbsp;</span><span style="color: rgb(23,43,77);text-decoration: none;">использовавшегося для аутентификации пользовательской сессии по SSH.</span></p>
<p style="text-align: left;"><span style="color: rgb(23,43,77);text-decoration: none;">Заполняется только в случае, если пользовательская сессия создана в результате подключения по SSH с аутентификацией при помощи ключевой пары.</span></p></td>
<td><span style="color: rgb(0,0,0);">3072</span></td></tr></tbody></table>
<h2><span style="color: rgb(23,43,77);">LogonHistoryFields</span></h2>
<p>Набор полей, описывающих исторические данные по количеству логонов, под ассоциированной с событием учётной записью или IP.&nbsp;Если в конфигурационном файле EDR параметр providers: audit: logonHistoryWindow принимает нулевое значение, поля auth_btmp_* в событии не отражаются.</p>
<table class="fixed-width wrapped" style="width: 78.7022%;"><colgroup><col style="width: 14.6181%;" /><col style="width: 8.85179%;" /><col style="width: 34.3449%;" /><col style="width: 42.1852%;" /></colgroup>
<tbody>
<tr>
<th style="text-align: center;">
<p>Поле</p></th>
<th style="text-align: center;">
<p>Тип</p></th>
<th style="text-align: center;">
<p>Описание</p></th>
<th style="text-align: center;">
<p>Пример значения</p></th></tr>
<tr>
<td>auth_wtmp_ip_count</td>
<td style="text-align: left;">
<p><span style="color: rgb(23,43,77);text-decoration: none;"><span style="color: rgb(23,43,77);">number</span></span></p></td>
<td style="text-align: left;">
<p><span style="color: rgb(23,43,77);text-decoration: none;">Общее зафиксированное количество успешных входов в систему с заданного адреса (как правило фигурирует в поля <span style="color: rgb(52,55,65);">net_src_ipv4 или net_src_ipv6), полученное из файла wtmp</span></span></p></td>
<td>10</td></tr>
<tr>
<td><span style="color: rgb(52,55,65);">auth_wtmp_usr_count</span></td>
<td><span style="color: rgb(23,43,77);">number</span></td>
<td><span style="color: rgb(23,43,77);">Общее зафиксированное количество успешных входов в систему пользователя под заданным именем (как правило фигурирует в поле usr_tgt_name)</span><span style="color: rgb(23,43,77);"><span style="color: rgb(23,43,77);text-decoration: none;"><span style="color: rgb(52,55,65);">, полученное из файла wtmp</span></span></span></td>
<td>5</td></tr>
<tr>
<td><span style="color: rgb(52,55,65);">auth_btmp_ip_count</span></td>
<td><span style="color: rgb(23,43,77);">number</span></td>
<td><span style="color: rgb(23,43,77);">Количество<span>&nbsp;</span>неуспешных<span>&nbsp;</span>входов в систему <span style="color: rgb(23,43,77);text-decoration: none;">с заданного адреса (как правило фигурирует в поля <span style="color: rgb(52,55,65);">net_src_ipv4 или net_src_ipv6),</span></span><span><span style="color: rgb(23,43,77);text-decoration: none;"><span style="color: rgb(52,55,65);">&nbsp;полученное из файла btmp</span></span></span></span></td>
<td>1</td></tr>
<tr>
<td><span style="color: rgb(52,55,65);">auth_btmp_usr_count</span></td>
<td><span style="color: rgb(23,43,77);">number</span></td>
<td><span style="color: rgb(23,43,77);">Количество<span>&nbsp;</span>неуспешных<span>&nbsp;</span>входов в систему под заданным именем (как правило фигурирует в поле usr_tgt_name)<span><span style="color: rgb(23,43,77);text-decoration: none;"><span style="color: rgb(52,55,65);">, полученное из файла btmp</span></span></span></span></td>
<td>0</td></tr>
<tr>
<td><span style="color: rgb(52,55,65);">auth_btmp_time_window</span></td>
<td>
<p style="text-align: left;"><span style="color: rgb(23,43,77);">number</span></p></td>
<td>
<p style="text-align: left;">Размер интервала времени<span style="color: rgb(23,43,77);text-decoration: none;"><span>&nbsp;</span>(в секундах), используемого для подсчёта количества предшествовавших входу неуспешных попыток.</span></p>
<p style="text-align: left;">Максимальный размер интервала задается параметром<span>&nbsp;</span><code>logonHistoryWindow</code><span>&nbsp;</span>в соответствующей секции конфигурационного файла EDR-агента.</p></td>
<td>300</td></tr></tbody></table>
<h2><span style="color: rgb(23,43,77);">YaraProcessImageFields</span></h2>
<p>Набор полей, содержащих результаты yara-проверки исполняемого файла процесса.</p>
<table class="fixed-width wrapped" style="width: 78.8669%;"><colgroup><col style="width: 14.4812%;" /><col style="width: 9.12201%;" /><col style="width: 34.2645%;" /><col style="width: 42.0753%;" /></colgroup>
<tbody>
<tr>
<th style="text-align: center;">
<p>Поле</p></th>
<th style="text-align: center;">
<p>Тип</p></th>
<th style="text-align: center;">
<p>Описание</p></th>
<th style="text-align: center;">
<p>Пример значения</p></th></tr>
<tr>
<td>proc_file_yara_scope</td>
<td style="text-align: left;">string</td>
<td style="text-align: left;">
<p>Тип проверенного yara объекта. При проверке исполняемого файла процесса заполняется значением &quot;File&quot;</p></td>
<td>File</td></tr>
<tr>
<td>proc_file_yara_rule_set</td>
<td>string</td>
<td>Применяемый набор yara-правил</td>
<td>../yara/upx.yara</td></tr>
<tr>
<td>proc_file_yara_rule_set_id</td>
<td>string</td>
<td>Хеш набора применяемого набора правил</td>
<td>7DAC2CCAAD6C5F60120083B70BAB2F332AB4DA0126F0DDD0E0F4D47A22A73470</td></tr>
<tr>
<td>proc_file_yara_status</td>
<td><span style="color: rgb(23,43,77);">number</span></td>
<td>
<p>Интегрированный результат сканирования:&nbsp;</p>
<p>0 - проверка не выполнялась (нет правил, произошла ошибка или объект превышает лимиты вычисления);<br />1 - проверка выполнена, ничего не обнаружено<br />2 - сработало как минимум одно yara-правило</p></td>
<td>2</td></tr>
<tr>
<td>proc_file_yara_matches</td>
<td><span style="color: rgb(23,43,77);">number</span></td>
<td>Количество сработавших правил</td>
<td>4</td></tr>
<tr>
<td>proc_file_yara_rule_name</td>
<td>string</td>
<td>Имена сработавших yara-правил и имена переменных из правил, значения которых были обнаружены в файле, в формате: &quot;yara_rule_name_1-$var1&quot;|&quot;yara_rule_name_2-$var2&quot;|&quot;yara_rule_name_3-$var3&quot;</td>
<td>fs_mwr_webshell__2_520_job_ma1_ma4_2-$x_php |fs_mwr_webshell__2_520_icesword_job_ma1_ma4_2-$fp</td></tr>
<tr>
<td>proc_file_yara_rule_tag</td>
<td>string</td>
<td>Объединение тегов всех сработавших yara-правил, разделённых символом &quot;|&quot;</td>
<td>malicious|apt|hunting|</td></tr></tbody></table>
<h2><span style="color: rgb(23,43,77);">YaraProcessFields</span></h2>
<p>Набор полей, содержащих результаты yara-проверки памяти процесса.</p>
<table class="fixed-width wrapped" style="width: 79.3165%;"><colgroup><col style="width: 13.6055%;" /><col style="width: 9.46712%;" /><col style="width: 34.4104%;" /><col style="width: 42.517%;" /></colgroup>
<tbody>
<tr>
<th style="text-align: center;">
<p>Поле</p></th>
<th style="text-align: center;">
<p>Тип</p></th>
<th style="text-align: center;">
<p>Описание</p></th>
<th style="text-align: center;">
<p>Пример значения</p></th></tr>
<tr>
<td>proc_yara_scope</td>
<td style="text-align: left;">string</td>
<td style="text-align: left;">
<p>Тип проверенного yara объекта. При проверке памяти процесса заполняется значением &quot;Memory&quot;</p></td>
<td>
<ul>
<li>Memory</li></ul></td></tr>
<tr>
<td>proc_yara_rule_set</td>
<td>string</td>
<td>Применяемый набор yara-правил</td>
<td>../yara/upx.yara</td></tr>
<tr>
<td>proc_yara_rule_set_id</td>
<td>string</td>
<td>Хеш набора применяемого набора правил</td>
<td>7DAC2CCAAD6C5F60120083B70BAB2F332AB4DA0126F0DDD0E0F4D47A22A73470</td></tr>
<tr>
<td>proc_yara_status</td>
<td><span style="color: rgb(23,43,77);">number</span></td>
<td>
<p>Интегрированный результат сканирования:&nbsp;</p>
<p>0 - проверка не выполнялась (нет правил, произошла ошибка или объект превышает лимиты вычисления);<br />1 - проверка выполнена, ничего не обнаружено<br />2 - сработало как минимум одно yara-правило</p></td>
<td>2</td></tr>
<tr>
<td>proc_yara_matches</td>
<td><span style="color: rgb(23,43,77);">number</span></td>
<td>Количество сработавших правил</td>
<td>4</td></tr>
<tr>
<td>proc_yara_rule_name</td>
<td>string</td>
<td>Имена сработавших yara-правил и имена переменных из правил, значения которых были обнаружены в файле, в формате: &quot;yara_rule_name_1-$var1&quot;|&quot;yara_rule_name_2-$var2&quot;|&quot;yara_rule_name_3-$var3&quot;</td>
<td>fs_mwr_webshell__2_520_job_ma1_ma4_2-$x_php |fs_mwr_webshell__2_520_icesword_job_ma1_ma4_2-$fp</td></tr>
<tr>
<td>proc_yara_rule_tag</td>
<td>string</td>
<td>Объединение тегов всех сработавших yara-правил, разделённых символом &quot;|&quot;</td>
<td>malicious|apt|hunting|</td></tr></tbody></table>
<h2><span style="color: rgb(23,43,77);">YaraParentProcessImageFields</span></h2>
<p>Набор полей, содержащих результаты yara-проверки исполняемого файла процесса.</p>
<table class="fixed-width wrapped" style="width: 79.2716%;"><colgroup><col style="width: 13.1594%;" /><col style="width: 9.92626%;" /><col style="width: 34.4867%;" /><col style="width: 42.371%;" /></colgroup>
<tbody>
<tr>
<th style="text-align: center;">
<p>Поле</p></th>
<th style="text-align: center;">
<p>Тип</p></th>
<th style="text-align: center;">
<p>Описание</p></th>
<th style="text-align: center;">
<p>Пример значения</p></th></tr>
<tr>
<td>proc_p_file_yara_scope</td>
<td style="text-align: left;">string</td>
<td style="text-align: left;">
<p>Тип проверенного yara объекта. При проверке исполняемого файла процесса заполняется значением &quot;File&quot;</p></td>
<td>File</td></tr>
<tr>
<td>proc_p_file_yara_rule_set</td>
<td>string</td>
<td>Применяемый набор yara-правил</td>
<td>../yara/upx.yara</td></tr>
<tr>
<td>proc_p_file_yara_rule_set_id</td>
<td>string</td>
<td>Хеш набора применяемого набора правил</td>
<td>7DAC2CCAAD6C5F60120083B70BAB2F332AB4DA0126F0DDD0E0F4D47A22A73470</td></tr>
<tr>
<td>proc_p_file_yara_status</td>
<td><span style="color: rgb(23,43,77);">number</span></td>
<td>
<p>Интегрированный результат сканирования:&nbsp;</p>
<p>0 - проверка не выполнялась (нет правил, произошла ошибка или объект превышает лимиты вычисления);<br />1 - проверка выполнена, ничего не обнаружено<br />2 - сработало как минимум одно yara-правило</p></td>
<td>2</td></tr>
<tr>
<td>proc_p_file_yara_matches</td>
<td><span style="color: rgb(23,43,77);">number</span></td>
<td>Количество сработавших правил</td>
<td>4</td></tr>
<tr>
<td>proc_p_file_yara_rule_name</td>
<td>string</td>
<td>Имена сработавших yara-правил и имена переменных из правил, значения которых были обнаружены в файле, в формате: &quot;yara_rule_name_1-$var1&quot;|&quot;yara_rule_name_2-$var2&quot;|&quot;yara_rule_name_3-$var3&quot;</td>
<td>fs_mwr_webshell__2_520_job_ma1_ma4_2-$x_php |fs_mwr_webshell__2_520_icesword_job_ma1_ma4_2-$fp</td></tr>
<tr>
<td>proc_p_file_yara_rule_tag</td>
<td>string</td>
<td>Объединение тегов всех сработавших yara-правил, разделённых символом &quot;|&quot;</td>
<td>malicious|apt|hunting|</td></tr></tbody></table>
<h2><span style="color: rgb(23,43,77);">YaraParentProcessFields</span></h2>
<p>Набор полей, содержащих результаты yara-проверки памяти процесса.</p>
<table class="fixed-width wrapped" style="width: 79.0468%;"><colgroup><col style="width: 13.2537%;" /><col style="width: 9.67008%;" /><col style="width: 34.8123%;" /><col style="width: 42.2639%;" /></colgroup>
<tbody>
<tr>
<th style="text-align: center;">
<p>Поле</p></th>
<th style="text-align: center;">
<p>Тип</p></th>
<th style="text-align: center;">
<p>Описание</p></th>
<th style="text-align: center;">
<p>Пример значения</p></th></tr>
<tr>
<td>proc_p_yara_scope</td>
<td style="text-align: left;">string</td>
<td style="text-align: left;">
<p>Тип проверенного yara объекта. При проверке памяти процесса заполняется значением &quot;Memory&quot;</p></td>
<td>
<ul>
<li>Memory</li></ul></td></tr>
<tr>
<td>proc_p_yara_rule_set</td>
<td>string</td>
<td>Применяемый набор yara-правил</td>
<td>../yara/upx.yara</td></tr>
<tr>
<td>proc_p_yara_rule_set_id</td>
<td>string</td>
<td>Хеш набора применяемого набора правил</td>
<td>7DAC2CCAAD6C5F60120083B70BAB2F332AB4DA0126F0DDD0E0F4D47A22A73470</td></tr>
<tr>
<td>proc_p_yara_status</td>
<td><span style="color: rgb(23,43,77);">number</span></td>
<td>
<p>Интегрированный результат сканирования:&nbsp;</p>
<p>0 - проверка не выполнялась (нет правил, произошла ошибка или объект превышает лимиты вычисления);<br />1 - проверка выполнена, ничего не обнаружено<br />2 - сработало как минимум одно yara-правило</p></td>
<td>2</td></tr>
<tr>
<td>proc_p_yara_matches</td>
<td><span style="color: rgb(23,43,77);">number</span></td>
<td>Количество сработавших правил</td>
<td>4</td></tr>
<tr>
<td>proc_p_yara_rule_name</td>
<td>string</td>
<td>Имена сработавших yara-правил и имена переменных из правил, значения которых были обнаружены в файле, в формате: &quot;yara_rule_name_1-$var1&quot;|&quot;yara_rule_name_2-$var2&quot;|&quot;yara_rule_name_3-$var3&quot;</td>
<td>fs_mwr_webshell__2_520_job_ma1_ma4_2-$x_php |fs_mwr_webshell__2_520_icesword_job_ma1_ma4_2-$fp</td></tr>
<tr>
<td>proc_p_yara_rule_tag</td>
<td>string</td>
<td>Объединение тегов всех сработавших yara-правил, разделённых символом &quot;|&quot;</td>
<td>malicious|apt|hunting|</td></tr></tbody></table>
<h2><span style="color: rgb(23,43,77);">YaraFileFields</span></h2>
<p>Набор полей, содержащих результаты yara-проверки файла.</p>
<table class="fixed-width wrapped" style="width: 79.0467%;"><colgroup><col style="width: 13.4243%;" /><col style="width: 8.98748%;" /><col style="width: 34.6985%;" /><col style="width: 42.8328%;" /></colgroup>
<tbody>
<tr>
<th style="text-align: center;">
<p>Поле</p></th>
<th style="text-align: center;">
<p>Тип</p></th>
<th style="text-align: center;">
<p>Описание</p></th>
<th style="text-align: center;">
<p>Пример значения</p></th></tr>
<tr>
<td>file_yara_scope</td>
<td style="text-align: left;">string</td>
<td style="text-align: left;">
<p>Тип проверенного yara объекта. При проверке файла заполняется значением &quot;File&quot;</p></td>
<td>File</td></tr>
<tr>
<td>file_yara_rule_set</td>
<td>string</td>
<td>Применяемый набор yara-правил</td>
<td>../yara/upx.yara</td></tr>
<tr>
<td>file_yara_rule_set_id</td>
<td>string</td>
<td>Хеш набора применяемого набора правил</td>
<td>7DAC2CCAAD6C5F60120083B70BAB2F332AB4DA0126F0DDD0E0F4D47A22A73470</td></tr>
<tr>
<td>file_yara_status</td>
<td><span style="color: rgb(23,43,77);">number</span></td>
<td>
<p>Интегрированный результат сканирования:&nbsp;</p>
<p>0 - проверка не выполнялась (нет правил, произошла ошибка или объект превышает лимиты вычисления);<br />1 - проверка выполнена, ничего не обнаружено<br />2 - сработало как минимум одно yara-правило</p></td>
<td>2</td></tr>
<tr>
<td>file_yara_matches</td>
<td><span style="color: rgb(23,43,77);">number</span></td>
<td>Количество сработавших правил</td>
<td>4</td></tr>
<tr>
<td>file_yara_rule_name</td>
<td>string</td>
<td>Имена сработавших yara-правил и имена переменных из правил, значения которых были обнаружены в файле, в формате: &quot;yara_rule_name_1-$var1&quot;|&quot;yara_rule_name_2-$var2&quot;|&quot;yara_rule_name_3-$var3&quot;</td>
<td>fs_mwr_webshell__2_520_job_ma1_ma4_2-$x_php |fs_mwr_webshell__2_520_icesword_job_ma1_ma4_2-$fp</td></tr>
<tr>
<td>file_yara_rule_tag</td>
<td>string</td>
<td>Объединение тегов всех сработавших yara-правил, разделённых символом &quot;|&quot;</td>
<td>malicious|apt|hunting|</td></tr></tbody></table>
<h1>Инвентаризация общего состояния системы</h1>
<h2>HostInfo</h2>
<p>Данное событие содержит общую информацию о хосте, с которого выполняется сбор данных.</p>
<table class="fixed-width wrapped" style="width: 76.2743%;"><colgroup><col style="width: 14.7176%;" /><col style="width: 9.62609%;" /><col style="width: 36.7542%;" /><col style="width: 38.8226%;" /></colgroup>
<tbody>
<tr>
<th style="text-align: center;">
<p>Поле</p></th>
<th style="text-align: center;">
<p>Тип</p></th>
<th style="text-align: center;">
<p>Описание</p></th>
<th style="text-align: center;">
<p>Пример значения</p></th></tr>
<tr>
<td>
<p>event_id</p></td>
<td>number</td>
<td>420</td>
<td><br /></td></tr>
<tr>
<td>
<p>event_type</p></td>
<td><span style="color: rgb(23,43,77);text-decoration: none;"><span style="color: rgb(23,43,77);">string</span></span></td>
<td>HostInfo</td>
<td><br /></td></tr>
<tr>
<td>
<p>event_type_vendor</p></td>
<td><span style="color: rgb(23,43,77);text-decoration: none;"><span style="color: rgb(23,43,77);">string</span></span></td>
<td>EndpointState</td>
<td><br /></td></tr>
<tr>
<td>
<p>event_*</p>
<p>rule_*</p></td>
<td><a href="#EventFields" rel="nofollow">EventFields</a></td>
<td>Набор полей, описывающих служебные атрибуты события</td>
<td><br /></td></tr>
<tr>
<td>dev_*</td>
<td><a href="#DeviceFields" rel="nofollow">DeviceFields</a></td>
<td>Набор полей, описывающих хост, с которого было получено событие.</td>
<td><br /></td></tr>
<tr>
<td>
<p>sensor_*</p>
<p>customer_*</p></td>
<td><a href="#SensorFields" rel="nofollow">SensorFields</a></td>
<td>Набор полей, описывающих агент, выполнивший генерацию события, и использованную конфигурацию.</td>
<td><br /></td></tr>
<tr>
<td>inventory_*</td>
<td><a href="#InventoryFields" rel="nofollow">InventoryFields</a></td>
<td>Набор полей, описывающих параметры группы инвентаризации конфигурационного файла агента, на базе которой был выполнен сбор инвентаризационных данных.</td>
<td><br /></td></tr>
<tr>
<td>dev_boot_time</td>
<td><span style="color: rgb(23,43,77);text-decoration: none;"><span style="color: rgb(23,43,77);">string</span></span></td>
<td>Время загрузки хоста в формате ISO8601.</td>
<td>2023-10-02T09:53:45.666</td></tr>
<tr>
<td><code>dev_domain</code></td>
<td><span style="color: rgb(23,43,77);text-decoration: none;"><span style="color: rgb(23,43,77);">string</span></span></td>
<td>Имя присоединенного Active Directory домена хоста.</td>
<td>thdomain.loc</td></tr>
<tr>
<td>dev_isvirtual</td>
<td>bool</td>
<td>Признак, указывающий является-ли данный хост виртуальным (запущенным под управлением гипервизора).</td>
<td>true</td></tr>
<tr>
<td>dev_os_family</td>
<td><span style="color: rgb(23,43,77);text-decoration: none;"><span style="color: rgb(23,43,77);">string</span></span></td>
<td>ID дистрибутива ОС.</td>
<td>centos</td></tr>
<tr>
<td>dev_os_version</td>
<td><span style="color: rgb(23,43,77);text-decoration: none;"><span style="color: rgb(23,43,77);">string</span></span></td>
<td>ID версии ОС.</td>
<td>22.04</td></tr>
<tr>
<td>dev_time_zone</td>
<td><span style="color: rgb(23,43,77);text-decoration: none;"><span style="color: rgb(23,43,77);">string</span></span></td>
<td>Часовая зона хоста в формате &quot;&lt;sign&gt;&lt;hh&gt;:&lt;mm&gt;&quot;.</td>
<td>+03:00</td></tr>
<tr>
<td>dev_users</td>
<td><span style="color: rgb(23,43,77);text-decoration: none;"><span style="color: rgb(23,43,77);">string</span></span></td>
<td>Список активных на момент сбора события сессий пользователей в формате uid(name)[,uid(name)...].</td>
<td>1000(admin),1001(user)</td></tr>
<tr>
<td>sensor_install_time</td>
<td><span style="color: rgb(23,43,77);text-decoration: none;"><span style="color: rgb(23,43,77);">string</span></span></td>
<td>Время установки текущей версии агента EDR в формате ISO8601.</td>
<td><span style="color: rgb(23,43,77);">2021-02-24T09:47:48.687</span></td></tr>
<tr>
<td>sensor_install_age</td>
<td><span style="color: rgb(23,43,77);">number</span></td>
<td>Количество секунд с момента установки агента EDR до момента формирования события</td>
<td><span style="color: rgb(23,43,77);">546</span></td></tr></tbody></table>
<h1>Инвентаризация процессов</h1>
<h2>ProcessInfo</h2>
<p>Данное событие генерируется при инвентаризации запущенных процессов.</p>
<table class="fixed-width wrapped" style="width: 1460.0px;"><colgroup><col style="width: 197.0px;" /><col style="width: 178.0px;" /><col style="width: 623.0px;" /><col style="width: 461.0px;" /></colgroup>
<tbody>
<tr>
<th style="text-align: center;">
<p>Поле</p></th>
<th style="text-align: center;">
<p>Тип</p></th>
<th style="text-align: center;">
<p>Описание</p></th>
<th style="text-align: center;">
<p>Пример значения</p></th></tr>
<tr>
<td>
<p>event_id</p></td>
<td>number</td>
<td>47</td>
<td><br /></td></tr>
<tr>
<td>
<p>event_type</p></td>
<td><span style="color: rgb(23,43,77);text-decoration: none;"><span style="color: rgb(23,43,77);">string</span></span></td>
<td>ProcessInfo</td>
<td><br /></td></tr>
<tr>
<td>
<p>event_type_vendor</p></td>
<td><span style="color: rgb(23,43,77);text-decoration: none;"><span style="color: rgb(23,43,77);">string</span></span></td>
<td>ProcessFound</td>
<td><br /></td></tr>
<tr>
<td>
<p>event_*</p>
<p>rule_*</p></td>
<td><a href="#EventFields" rel="nofollow">EventFields</a></td>
<td>Набор полей, описывающих служебные атрибуты события</td>
<td><br /></td></tr>
<tr>
<td>dev_*</td>
<td><a href="#DeviceFields" rel="nofollow">DeviceFields</a></td>
<td>Набор полей, описывающих хост, с которого было получено событие.</td>
<td><br /></td></tr>
<tr>
<td>
<p>sensor_*</p>
<p>customer_*</p></td>
<td><a href="#SensorFields" rel="nofollow">SensorFields</a></td>
<td>Набор полей, описывающих агент, выполнивший генерацию события, и использованную конфигурацию.</td>
<td><br /></td></tr>
<tr>
<td>inventory_*</td>
<td><a href="#InventoryFields" rel="nofollow">InventoryFields</a></td>
<td>Набор полей, описывающих параметры группы инвентаризации конфигурационного файла агента, на базе которой был выполнен сбор инвентаризационных данных.</td>
<td><br /></td></tr>
<tr>
<td>
<p>proc_</p></td>
<td>
<p><span style="color: rgb(23,43,77);"><a href="#ProcessFields" rel="nofollow">ProcessFields</a></span></p></td>
<td>
<p><span style="color: rgb(23,43,77);">Набор полей, описывающих процесса</span></p></td>
<td>
<p><br /></p></td></tr>
<tr>
<td>proc_file_yara_*</td>
<td><a href="#YaraProcessImageFields" rel="nofollow">YaraProcessImageFields</a></td>
<td><span style="color: rgb(23,43,77);">Набор полей, содержащих результаты yara-сканирования исполняемого файла процесса. Добавляется только в том случае, если EDR-правило, на базе которого было сформировано соответствующее событие, вызывает yara-сканирование исполняемогой файла процесса</span></td>
<td><span style="color: rgb(23,43,77);"><br /></span></td></tr>
<tr>
<td>proc_yara_*</td>
<td><a href="#YaraProcessFields" rel="nofollow">YaraProcessFields</a></td>
<td><span style="color: rgb(23,43,77);">Набор полей, содержащих результаты yara-сканирования памяти процесса. Добавляется только в том случае, если EDR-правило, на базе которого было сформировано соответствующее событие, вызывает yara-сканирование памяти процесса</span></td>
<td><span style="color: rgb(23,43,77);"><br /></span></td></tr>
<tr>
<td>
<p>proc_p_*</p></td>
<td>
<p><span style="color: rgb(23,43,77);"><a href="#ParentProcessFields" rel="nofollow">ParentProcessFields</a></span></p></td>
<td>
<p><span style="color: rgb(23,43,77);">Набор полей, описывающих процесс родителя</span></p></td>
<td>
<p><br /></p></td></tr>
<tr>
<td>
<p>container_*</p></td>
<td>
<p><span style="color: rgb(23,43,77);"><a href="#ContainerFileds" rel="nofollow">ContainerFileds</a></span></p></td>
<td>
<p><span style="color: rgb(23,43,77);">Набор полей, описывающий контейнер, в котором запущен процесс</span></p></td>
<td>
<p><br /></p></td></tr>
<tr>
<td>
<p>cmdline</p></td>
<td>
<p><span style="color: rgb(23,43,77);">string</span></p></td>
<td>
<p><span style="color: rgb(23,43,77);">Командная строка, использовавшаяся для запуска процесса.</span></p>
<p><span style="color: rgb(23,43,77);">В событии ProcessInfo вместо поля proc_cmdline для командной строки используется поле cmdline</span></p></td>
<td>
<p>/usr/bin/atop -R -w /var/log/atop/atop_20231009 600</p></td></tr></tbody></table>
<h1>Инвентаризация истории команд</h1>
<h2>ConsoleCommandInfo</h2>
<p>Данное событие содержит информацию о команде, обнаруженной в файле с историей вводимых команд. Событие генерируется на каждую команду, обнаруженную в следующих файлах (состав контролируемых файлов задаётся конфигурационным файлом EDR):</p>
<ul>
<li>&nbsp;~/.zsh_history</li>
<li>~/.zhistory</li>
<li>~/.tcsh_history</li>
<li>~/.sqlite_history</li>
<li>~/.sh_history</li>
<li>~/.rediscli_history</li>
<li>~/.python_history</li>
<li>~/.psql_history</li>
<li>~/.php_history</li>
<li>~/.mysql_history</li>
<li>~/.msf4/history</li>
<li>~/.mongodb/mongosh/.mongosh_repl_history</li>
<li>~/.local/share/ion/history</li>
<li>~/.local/share/fish/fish_history</li>
<li>~/.lesshst</li>
<li>~/.ksh_history</li>
<li>~/.history</li>
<li>~/.es_history</li>
<li>~/.dbshell</li>
<li>~/.csh_history</li>
<li>~/.bash_history</li>
<li>~/.atftp_history</li>
<li>~/.ash_history</li>
<li>/var/lib/postgresql/.psql_history</li>
<li>/var/lib/mysql/.mysql_history</li>
<li>/lib/pgsql/.psql_history</li>
<li>/lib/mysql/.mysql_history</li></ul>
<table class="fixed-width wrapped" style="width: 77.1238%;"><colgroup><col style="width: 15.1849%;" /><col style="width: 13.2966%;" /><col style="width: 32.7302%;" /><col style="width: 38.7884%;" /></colgroup>
<tbody>
<tr>
<th style="text-align: center;">
<p>Поле</p></th>
<th style="text-align: center;">
<p>Тип</p></th>
<th style="text-align: center;">
<p>Описание</p></th>
<th style="text-align: center;">
<p>Пример значения</p></th></tr>
<tr>
<td>
<p>event_id</p></td>
<td>number</td>
<td>161</td>
<td><br /></td></tr>
<tr>
<td>
<p>event_type</p></td>
<td><span style="color: rgb(23,43,77);text-decoration: none;"><span style="color: rgb(23,43,77);">string</span></span></td>
<td>ConsoleCommandInfo</td>
<td><br /></td></tr>
<tr>
<td>
<p>event_type_vendor</p></td>
<td><span style="color: rgb(23,43,77);text-decoration: none;"><span style="color: rgb(23,43,77);">string</span></span></td>
<td>CommandHistoryFound</td>
<td><br /></td></tr>
<tr>
<td>
<p>event_*</p>
<p>rule_*</p></td>
<td><a href="#EventFields" rel="nofollow">EventFields</a></td>
<td>Набор полей, описывающих служебные атрибуты события</td>
<td><br /></td></tr>
<tr>
<td>dev_*</td>
<td><a href="#DeviceFields" rel="nofollow">DeviceFields</a></td>
<td>Набор полей, описывающих хост, с которого было получено событие.</td>
<td><br /></td></tr>
<tr>
<td>
<p>sensor_*</p>
<p>customer_*</p></td>
<td><a href="#SensorFields" rel="nofollow">SensorFields</a></td>
<td>Набор полей, описывающих агент, выполнивший генерацию события, и использованную конфигурацию.</td>
<td><br /></td></tr>
<tr>
<td>inventory_*</td>
<td><a href="#InventoryFields" rel="nofollow">InventoryFields</a></td>
<td>
<p>Набор полей, описывающих параметры группы инвентаризации конфигурационного файла агента, на базе которой был выполнен сбор инвентаризационных данных.</p>
<p>Поле inventory_op_type принимает значение Added в следующих случаях:</p>
<ul>
<li>обнаружение новой команды в истории;</li></ul>
<p>Поле inventory_op_type принимает значение Deleted в следующих случаях:</p>
<ul>
<li>удалении команды из истории;</li></ul>
<p>События со значением inventory_op_type == Modified не генерируются;</p>
<p>Ротация истории команд (удалили N сначала, дописали M с конца) не приводит к появлению Added/Deleted событий для всех оставшихся в файле команд;</p></td>
<td><br /></td></tr>
<tr>
<td>cmdline</td>
<td><span style="color: rgb(23,43,77);">string</span></td>
<td><span style="color: rgb(23,43,77);">Команда, сохраненная в истории</span></td>
<td><span style="color: rgb(52,55,65);">use auxiliary/scanner/smb/smb_login</span></td></tr>
<tr>
<td>cmdline_time</td>
<td><span style="color: rgb(23,43,77);">string</span></td>
<td><span style="color: rgb(23,43,77);">Время выполнения команды в формате<span>&nbsp;</span></span><span style="color: rgb(23,43,77);text-decoration: none;">ISO8601</span><span style="color: rgb(23,43,77);">, если оно доступно</span></td>
<td><span style="color: rgb(52,55,65);"><span style="color: rgb(23,43,77);">2021-07-28T03:05:59.478</span></span></td></tr>
<tr>
<td>file_path</td>
<td><span style="color: rgb(23,43,77);">string</span></td>
<td><span style="color: rgb(23,43,77);">Путь к файлу с историей команд</span></td>
<td><span style="color: rgb(52,55,65);"><span style="color: rgb(23,43,77);">/home/testuser/.bash_history</span></span></td></tr>
<tr>
<td>file_*</td>
<td><span style="color: rgb(23,43,77);"><a href="#FileFields" rel="nofollow">FileFields</a></span></td>
<td><span style="color: rgb(23,43,77);">Набор полей, описывающих параметры файла с историей команд, из которого была получена текущая запись истории</span></td>
<td><span style="color: rgb(52,55,65);"><span style="color: rgb(23,43,77);"><br /></span></span></td></tr>
<tr>
<td>file_line</td>
<td><span style="color: rgb(23,43,77);">number</span></td>
<td><span style="color: rgb(23,43,77);">Номер строки, содержащей команду, в файле с историей команд.</span></td>
<td><span style="color: rgb(52,55,65);">65</span></td></tr>
<tr>
<td>file_lines</td>
<td><span style="color: rgb(23,43,77);">number</span></td>
<td><span style="color: rgb(23,43,77);">Общее число командных строк в файле с историей команд.</span></td>
<td><span style="color: rgb(52,55,65);">202</span></td></tr></tbody></table>
<h2>CommandOutput</h2>
<p>Событие генерируется периодически при выполнении заданной в файле конфигурации EDR команды, содержит либо полный вывод команды, либо часть вывода в зависимости от заданных настроек в конфигурации агента.&nbsp;</p>
<table class="fixed-width wrapped" style="width: 76.9335%;"><colgroup><col style="width: 14.7282%;" /><col style="width: 12.7411%;" /><col style="width: 33.3723%;" /><col style="width: 39.0999%;" /></colgroup>
<tbody>
<tr>
<th style="text-align: center;">
<p>Поле</p></th>
<th style="text-align: center;">
<p>Тип</p></th>
<th style="text-align: center;">
<p>Описание</p></th>
<th style="text-align: center;">
<p>Пример значения</p></th></tr>
<tr>
<td>
<p>event_id</p></td>
<td>number</td>
<td>162</td>
<td><br /></td></tr>
<tr>
<td>
<p>event_type</p></td>
<td><span style="color: rgb(23,43,77);text-decoration: none;"><span style="color: rgb(23,43,77);">string</span></span></td>
<td>CommandOutput</td>
<td><br /></td></tr>
<tr>
<td>
<p>event_type_vendor</p></td>
<td><span style="color: rgb(23,43,77);text-decoration: none;"><span style="color: rgb(23,43,77);">string</span></span></td>
<td>CommandOutput</td>
<td><br /></td></tr>
<tr>
<td>
<p>event_*</p>
<p>rule_*</p></td>
<td><a href="#EventFields" rel="nofollow">EventFields</a></td>
<td>Набор полей, описывающих служебные атрибуты события</td>
<td><br /></td></tr>
<tr>
<td>dev_*</td>
<td><a href="#DeviceFields" rel="nofollow">DeviceFields</a></td>
<td>Набор полей, описывающих хост, с которого было получено событие.</td>
<td><br /></td></tr>
<tr>
<td>
<p>sensor_*</p>
<p>customer_*</p></td>
<td><a href="#SensorFields" rel="nofollow">SensorFields</a></td>
<td>Набор полей, описывающих агент, выполнивший генерацию события, и использованную конфигурацию.</td>
<td><br /></td></tr>
<tr>
<td>inventory_*</td>
<td><a href="#InventoryFields" rel="nofollow">InventoryFields</a></td>
<td>Набор полей, описывающих параметры группы инвентаризации конфигурационного файла агента, на базе которой был выполнен сбор инвентаризационных данных.</td>
<td><br /></td></tr>
<tr>
<td>
<p>proc_cmdline</p></td>
<td>string</td>
<td>Выполненная командная строка, инициировавшая генерацию события.</td>
<td>( &nbsp;(type -p dpkg &gt;/dev/null &amp;&amp; `type -p dpkg` --verify | `type -p grep` -v \&quot; c \&quot;</td></tr>
<tr>
<td>
<p>script_text</p></td>
<td>string</td>
<td>
<p>Очередная часть стандартного потока вывода (stdout) команды.</p>
<p>Способ дробления вывода на части определяется параметром outputMode конфигурации EDR.</p>
<p>Если при выполнении команды возникла ошибка (op_status != 0), модулем будет сгенерировано единственное событие, в котором данное поле содержит первую часть стандартного потока ошибок (stderr).&nbsp;</p></td>
<td>??5?????? &nbsp; /usr/sbin/nologin</td></tr>
<tr>
<td>
<p>op_status</p></td>
<td><span style="color: rgb(23,43,77);">number</span></td>
<td>
<p>Код выхода командной строки.</p>
<p>(предупреждение) В случае, если выполнение команды было завершено по тайм-ауту (параметр конфигурации timeout), поле принимает значение -1, а к набору событий будет добавлено еще 1 событие, содержащее сообщение о принудительном завершении команды.</p></td>
<td>0</td></tr>
<tr>
<td>
<p>event_part</p></td>
<td><span style="color: rgb(23,43,77);">number</span></td>
<td>
<p>Номер очередной части вывода команды.</p>
<p>Нумерация начинается с 1 и заканчивается event_parts.</p></td>
<td>8</td></tr>
<tr>
<td>
<p>event_parts</p></td>
<td><span style="color: rgb(23,43,77);">number</span></td>
<td>
<p><span style="color: rgb(23,43,77);">Общее число частей в выводе команды.</span></p></td>
<td>15</td></tr></tbody></table>
<h1>Инвентаризация параметров конфигурации</h1>
<h2>KernelParamInfo</h2>
<p>Событие генерируется при инвентаризации значений заданных переменных ядра. Список наблюдаемых переменных определяется конфигурационным файлом EDR в параметре <span style="color: rgb(23,43,77);">kernelParams.</span></p>
<table class="fixed-width wrapped" style="width: 76.7986%;"><colgroup><col style="width: 14.4613%;" /><col style="width: 13.1733%;" /><col style="width: 31.4989%;" /><col style="width: 40.808%;" /></colgroup>
<tbody>
<tr>
<th style="text-align: center;">
<p>Поле</p></th>
<th style="text-align: center;">
<p>Тип</p></th>
<th style="text-align: center;">
<p>Описание</p></th>
<th style="text-align: center;">
<p>Пример значения</p></th></tr>
<tr>
<td>
<p>event_id</p></td>
<td>number</td>
<td>403</td>
<td><br /></td></tr>
<tr>
<td>
<p>event_type</p></td>
<td><span style="color: rgb(23,43,77);text-decoration: none;"><span style="color: rgb(23,43,77);">string</span></span></td>
<td>KernelParamInfo</td>
<td><br /></td></tr>
<tr>
<td>
<p>event_type_vendor</p></td>
<td><span style="color: rgb(23,43,77);text-decoration: none;"><span style="color: rgb(23,43,77);">string</span></span></td>
<td>KernelParameterFound</td>
<td><br /></td></tr>
<tr>
<td>
<p>event_*</p>
<p>rule_*</p></td>
<td><a href="#EventFields" rel="nofollow">EventFields</a></td>
<td>Набор полей, описывающих служебные атрибуты события</td>
<td><br /></td></tr>
<tr>
<td>dev_*</td>
<td><a href="#DeviceFields" rel="nofollow">DeviceFields</a></td>
<td>Набор полей, описывающих хост, с которого было получено событие.</td>
<td><br /></td></tr>
<tr>
<td>
<p>sensor_*</p>
<p>customer_*</p></td>
<td><a href="#SensorFields" rel="nofollow">SensorFields</a></td>
<td>Набор полей, описывающих агент, выполнивший генерацию события, и использованную конфигурацию.</td>
<td><br /></td></tr>
<tr>
<td>inventory_*</td>
<td><a href="#InventoryFields" rel="nofollow">InventoryFields</a></td>
<td>
<p>Набор полей, описывающих параметры группы инвентаризации конфигурационного файла агента, на базе которой был выполнен сбор инвентаризационных данных.</p>
<p>Поле inventory_op_type принимает значение Added в следующих случаях:</p>
<ul>
<li>обнаружение новой команды в истории;</li></ul>
<p>Поле inventory_op_type принимает значение Deleted в следующих случаях:</p>
<ul>
<li>удалении команды из истории;</li></ul>
<p>События со значением inventory_op_type == Modified не генерируются;</p>
<p>Ротация истории команд (удалили N сначала, дописали M с конца) не приводит к появлению Added/Deleted событий для всех оставшихся в файле команд;</p></td>
<td><br /></td></tr>
<tr>
<td>cfg_param</td>
<td>string</td>
<td>Имя заданной переменной ядра.</td>
<td>net.ipv4.conf.all.secure_redirects</td></tr>
<tr>
<td>cfg_param_value</td>
<td>string</td>
<td>
<p>Значение заданной переменной ядра.</p>
<p>В случае отсутствия в системе требуемой переменной поле принимает значение UNDEFINED.</p>
<p>Ограничение на длину строки 128 байт.</p></td>
<td>1</td></tr></tbody></table>
<h2>ConfigParamInfo</h2>
<p><span style="color: rgb(23,43,77);">EDR-агент позволяет выполнять инвентаризацию параметров заданных конфигурационных файлов в форматах KV (key-value), JSON и YAML. Список контролируемых конфигурационных файлов и их параметров задаётся в конфигурационном файле EDR.</span></p>
<p><span style="color: rgb(23,43,77);">Событие ConfigurationParameterFound генерируется на каждый контролируемый параметр из контролируемых конфигурационных файлов.</span></p>
<p>Мониторинг конфигурационных файлов KV:</p>
<ul>
<li>Результирующие событие содержи контекст конфигурационного файла, где был найден параметр;</li>
<li>Формат запроса: имя интересующего параметра, символ разделитель;</li>
<li>Обработка запроса: разбор строки файла по разделителю (если символ разделитель является space символом, то при разборе строки должен учитываться случай повторяющихся space символов);</li>
<li>События с значением inventory_op_type == Modified генерируются, когда изменены значение параметра ИЛИ контекст конфигурационного файла</li></ul>
<p>Мониторинг конфигурационных файлов YAML:</p>
<ul>
<li>Формат запроса с поддержкой вложенности: имя ключа или маска имени ключа;</li>
<li>Обработка запроса: результат запроса должен содержать раскрытые алиасы объявленных структур yaml;</li>
<li>События с значением inventory_op_type == Modified генерируются, когда изменено значение параметра.</li></ul>
<p>Мониторинг конфигурационных файлов JSON:</p>
<ul>
<li>Формат запроса с поддержкой вложенности: имя ключа или маска имени ключа;</li>
<li>События с значением inventory_op_type == Modified генерируются, когда изменено значение параметра.</li></ul>
<p><span style="color: rgb(23,43,77);">Событие ConfigurationParameterFound генерируется на каждый контролируемый параметр из контролируемых конфигурационных файлов.</span></p>
<table class="fixed-width wrapped" style="width: 78.0576%;"><colgroup><col style="width: 13.364%;" /><col style="width: 12.3847%;" /><col style="width: 33.2949%;" /><col style="width: 40.8986%;" /></colgroup>
<tbody>
<tr>
<th style="text-align: center;">
<p>Поле</p></th>
<th style="text-align: center;">
<p>Тип</p></th>
<th style="text-align: center;">
<p>Описание</p></th>
<th style="text-align: center;">
<p>Пример значения</p></th></tr>
<tr>
<td>
<p>event_id</p></td>
<td>number</td>
<td>405</td>
<td><br /></td></tr>
<tr>
<td>
<p>event_type</p></td>
<td><span style="color: rgb(23,43,77);text-decoration: none;"><span style="color: rgb(23,43,77);">string</span></span></td>
<td>ConfigParamInfo</td>
<td><br /></td></tr>
<tr>
<td>
<p>event_type_vendor</p></td>
<td><span style="color: rgb(23,43,77);text-decoration: none;"><span style="color: rgb(23,43,77);">string</span></span></td>
<td>ConfigurationParameterFound</td>
<td><br /></td></tr>
<tr>
<td>
<p>event_*</p>
<p>rule_*</p></td>
<td><a href="#EventFields" rel="nofollow">EventFields</a></td>
<td>Набор полей, описывающих служебные атрибуты события</td>
<td><br /></td></tr>
<tr>
<td>dev_*</td>
<td><a href="#DeviceFields" rel="nofollow">DeviceFields</a></td>
<td>Набор полей, описывающих хост, с которого было получено событие.</td>
<td><br /></td></tr>
<tr>
<td>
<p>sensor_*</p>
<p>customer_*</p></td>
<td><a href="#SensorFields" rel="nofollow">SensorFields</a></td>
<td>Набор полей, описывающих агент, выполнивший генерацию события, и использованную конфигурацию.</td>
<td><br /></td></tr>
<tr>
<td>inventory_*</td>
<td><a href="#InventoryFields" rel="nofollow">InventoryFields</a></td>
<td>
<p>Набор полей, описывающих параметры группы инвентаризации конфигурационного файла агента, на базе которой был выполнен сбор инвентаризационных данных.</p>
<p>Поле inventory_op_type принимает значение Added в следующих случаях:</p>
<ul>
<li>обнаружение новой команды в истории;</li></ul>
<p>Поле inventory_op_type принимает значение Deleted в следующих случаях:</p>
<ul>
<li>удалении команды из истории;</li></ul>
<p>События со значением inventory_op_type == Modified не генерируются;</p>
<p>Ротация истории команд (удалили N сначала, дописали M с конца) не приводит к появлению Added/Deleted событий для всех оставшихся в файле команд;</p></td>
<td><br /></td></tr>
<tr>
<td>cfg_param</td>
<td>string</td>
<td>Имя найденного параметра.</td>
<td>net.ipv4.conf.all.secure_redirects</td></tr>
<tr>
<td>cfg_param_value</td>
<td>string</td>
<td>
<p>Значение найденного параметра.</p>
<p>Принимает значение &quot;UNDEFINED&quot; в случае, если данный параметр не задан в инвентаризуемом конфигурационном файле.</p></td>
<td>1</td></tr>
<tr>
<td>file_line</td>
<td>number</td>
<td>
<p>Номер строки, в которой был найден параметр.</p>
<p>Не поддерживается для конфигурационных файлов в формате yaml/json.</p></td>
<td>44</td></tr>
<tr>
<td>file_path</td>
<td>string</td>
<td>
<p>Абсолютный путь к конфигурационному файлу, в котором ищется параметр.</p></td>
<td>/etc/sysctl.conf</td></tr>
<tr>
<td>file_content</td>
<td>string</td>
<td>
<p>Контекст конфигурационного файла, в котором был найден искомый параметр.</p>
<p>Необходимость получения контекста и его размер должны быть явно заданы в конфигурационном файле.</p></td>
<td># including spoofing attacks and man in the middle attacks through<br /># redirection. Some network environments, however, require that these<br /># settings are disabled so review and enable them as needed.<br />#<br /># Do not accept ICMP redirects (prevent MITM attacks)<br />net.ipv4.conf.all.accept_redirects = 0<br />net.ipv6.conf.all.accept_redirects = 0<br /># _or_<br /># Accept ICMP redirects only for gateways listed in our default<br /># gateway list (enabled by default)<br /># net.ipv4.conf.all.secure_redirects = 1</td></tr></tbody></table>
<h2>FileLineInfo</h2>
<p><span style="color: rgb(23,43,77);">Агент позволяет выполнять поиск в произвольных текстовых файлах по заданным регулярным выражениям (аналогично утилите grep). В конфигурации агента определяю файлы, в которых необходимо осуществлять поиск, набор регулярных выражений, а также периодичность запуска данного поиска. На каждую обнаруженную строку агент генерирует событие FileLineInfo.</span></p>
<table class="fixed-width wrapped" style="width: 77.8777%;"><colgroup><col style="width: 13.164%;" /><col style="width: 12.3557%;" /><col style="width: 33.314%;" /><col style="width: 41.1662%;" /></colgroup>
<tbody>
<tr>
<th style="text-align: center;">
<p>Поле</p></th>
<th style="text-align: center;">
<p>Тип</p></th>
<th style="text-align: center;">
<p>Описание</p></th>
<th style="text-align: center;">
<p>Пример значения</p></th></tr>
<tr>
<td>
<p>event_id</p></td>
<td>number</td>
<td>404</td>
<td><br /></td></tr>
<tr>
<td>
<p>event_type</p></td>
<td><span style="color: rgb(23,43,77);text-decoration: none;"><span style="color: rgb(23,43,77);">string</span></span></td>
<td>FileLineInfo</td>
<td><br /></td></tr>
<tr>
<td>
<p>event_type_vendor</p></td>
<td><span style="color: rgb(23,43,77);text-decoration: none;"><span style="color: rgb(23,43,77);">string</span></span></td>
<td>LineInFileFound</td>
<td><br /></td></tr>
<tr>
<td>
<p>event_*</p>
<p>rule_*</p></td>
<td><a href="#EventFields" rel="nofollow">EventFields</a></td>
<td>Набор полей, описывающих служебные атрибуты события</td>
<td><br /></td></tr>
<tr>
<td>dev_*</td>
<td><a href="#DeviceFields" rel="nofollow">DeviceFields</a></td>
<td>Набор полей, описывающих хост, с которого было получено событие.</td>
<td><br /></td></tr>
<tr>
<td>
<p>sensor_*</p>
<p>customer_*</p></td>
<td><a href="#SensorFields" rel="nofollow">SensorFields</a></td>
<td>Набор полей, описывающих агент, выполнивший генерацию события, и использованную конфигурацию.</td>
<td><br /></td></tr>
<tr>
<td>inventory_*</td>
<td><a href="#InventoryFields" rel="nofollow">InventoryFields</a></td>
<td>
<p>Набор полей, описывающих параметры группы инвентаризации конфигурационного файла агента, на базе которой был выполнен сбор инвентаризационных данных.</p></td>
<td><br /></td></tr>
<tr>
<td>file_path</td>
<td>string</td>
<td>Абсолютный путь к файлу, в котором ищется строка.</td>
<td>/etc/sysconfig/network-scripts/ifcfg-ens192</td></tr>
<tr>
<td>file_line</td>
<td>number</td>
<td>
<p>Номер строки в файле.</p>
<p>Если в конфигурации применяется параметр last, то строки нумеруются с конца, начиная с -1, далее в порядке убывания арифметической прогрессии (пример: -1, -2, -3, -4, -5, ...).</p></td>
<td>5</td></tr>
<tr>
<td>file_lines</td>
<td>number</td>
<td>
<p>Общее количество строк в файле.</p>
<p>Если в конфигурации применяется параметр last, то LinesTotal не заполняется.</p></td>
<td>8</td></tr>
<tr>
<td>file_match_pattern</td>
<td>string</td>
<td>Поле с результатом матчинга регулярного выражения (аналогично выделению цветом grep).</td>
<td>
<p>^[A-Z]*=[0-9]{1,3}\\.[0-9]{1,3}</p>
<p>\\.[0-9]{1,3}.[0-9]{1,3}</p></td></tr>
<tr>
<td>file_match</td>
<td>string</td>
<td>Содержимое строки, соответствующее одному из указанных регулярных выражений.</td>
<td>GATEWAY=10.3.130.1</td></tr>
<tr>
<td>file_content</td>
<td>string</td>
<td>
<p>Часть файла - отрезок текста от строки file_line-before до строки file_line+after.</p>
<p>начения before и after задаются в конфигурации агента</p></td>
<td>
<p># Generated by VMWare customization engine.</p>
<p>\nHWADDR=00:50:56:bd:b4:47\nNAME=ens192</p>
<p>\nGATEWAY=10.3.130.1</p>
<p>\nDEVICE=ens192\nONBOOT=yes\nUSERCTL=no</p>
<p>\nBOOTPROTO=none\nNETMASK=255.255.255.0</p></td></tr></tbody></table>
<h1>Инвентаризация контейнеров</h1>
<h2 class="auto-cursor-target">ContainerInfo</h2>
<h3><span style="color: rgb(23,43,77);">DockerContainerRunningFound</span></h3>
<p><span style="color: rgb(23,43,77);">Данное событие содержит информацию о запущенном или остановленном Docker-контейнере, обнаруженном на хосте.</span></p>
<table class="fixed-width wrapped" style="width: 66.2357%;"><colgroup><col style="width: 14.9881%;" /><col style="width: 13.1403%;" /><col style="width: 45.3748%;" /><col style="width: 26.4283%;" /></colgroup>
<tbody>
<tr>
<th style="text-align: center;">
<p>Поле</p></th>
<th style="text-align: center;">
<p>Тип</p></th>
<th style="text-align: center;">
<p>Описание</p></th>
<th style="text-align: center;">
<p>Пример значения</p></th></tr>
<tr>
<td>
<p>event_id</p></td>
<td>number</td>
<td>
<ul>
<li><span style="color: rgb(23,43,77);">302 -DockerContainerRunningFound</span></li>
<li><span style="color: rgb(23,43,77);">303 - DockerContainerStoppedFound</span></li></ul></td>
<td><br /></td></tr>
<tr>
<td>
<p>event_type</p></td>
<td><span style="color: rgb(23,43,77);text-decoration: none;"><span style="color: rgb(23,43,77);">string</span></span></td>
<td>ContainerInfo</td>
<td><br /></td></tr>
<tr>
<td>
<p>event_type_vendor</p></td>
<td><span style="color: rgb(23,43,77);text-decoration: none;"><span style="color: rgb(23,43,77);">string</span></span></td>
<td>
<ul>
<li><span style="color: rgb(23,43,77);">DockerContainerRunningFound - запущенный контейнер</span></li>
<li><span style="color: rgb(23,43,77);">DockerContainerStoppedFound - остановленный контейнер</span></li></ul></td>
<td><br /></td></tr>
<tr>
<td>
<p>event_*</p>
<p>rule_*</p></td>
<td><a href="#EventFields" rel="nofollow">EventFields</a></td>
<td>Набор полей, описывающих служебные атрибуты события</td>
<td><br /></td></tr>
<tr>
<td>dev_*</td>
<td><a href="#DeviceFields" rel="nofollow">DeviceFields</a></td>
<td>Набор полей, описывающих хост, с которого было получено событие.</td>
<td><br /></td></tr>
<tr>
<td>
<p>sensor_*</p>
<p>customer_*</p></td>
<td><a href="#SensorFields" rel="nofollow">SensorFields</a></td>
<td>Набор полей, описывающих агент, выполнивший генерацию события, и использованную конфигурацию.</td>
<td><br /></td></tr>
<tr>
<td>inventory_*</td>
<td><a href="#InventoryFields" rel="nofollow">InventoryFields</a></td>
<td>Набор полей, описывающих параметры группы инвентаризации конфигурационного файла агента, на базе которой был выполнен сбор инвентаризационных данных.</td>
<td><br /></td></tr>
<tr>
<td>
<p>container_*</p></td>
<td>
<p><span style="color: rgb(23,43,77);"><a href="#ContainerFileds" rel="nofollow">ContainerFileds</a></span></p></td>
<td>
<p>Базовый набор атрибутов контейнера</p></td>
<td>
<p><br /></p></td></tr>
<tr>
<td>
<p>container_*</p></td>
<td>
<p><span style="color: rgb(23,43,77);"><a href="#ContainerExtendedFields" rel="nofollow">ContainerExtendedFields</a></span></p></td>
<td>
<p>Расширенный набор атрибутов контейнера</p></td>
<td>
<p><br /></p></td></tr>
<tr>
<td>
<p>container_runtime</p></td>
<td>
<p><span style="color: rgb(23,43,77);">string</span></p></td>
<td>
<p>Используемая система контейнеризации - в данном событии всегда docker</p></td>
<td>
<p>docker</p></td></tr>
<tr>
<td>
<p>container_state</p></td>
<td>
<p><span style="color: rgb(23,43,77);">string</span></p></td>
<td>
<p>Состояние контейнера.</p>
<p>Возможные значения:</p>
<ul>
<li>running,</li>
<li>paused,</li>
<li>restarting.</li></ul></td>
<td>
<p>running</p></td></tr>
<tr>
<td>
<p>container_state_pid</p></td>
<td>
<p><span style="color: rgb(23,43,77);">number</span></p></td>
<td>
<p>PID родительского процесса контейнера.</p>
<p>Поле заполняется только для работающих контейнеров.</p></td>
<td>
<p>243564</p></td></tr>
<tr>
<td>
<p>container_uptime</p></td>
<td>
<p><span style="color: rgb(23,43,77);">number</span></p></td>
<td>
<p><span style="color: rgb(23,43,77);">Количество секунд с момента старта контейнера.</span></p></td>
<td>
<p>31337</p></td></tr></tbody></table>
<h3>DockerContainerStoppedFound</h3>
<p>Данное событие содержит информацию об остановленном Docker-контейнере, обнаруженном на хосте.</p>
<table class="fixed-width wrapped" style="width: 66.5533%;"><colgroup><col style="width: 14.0993%;" /><col style="width: 13.5543%;" /><col style="width: 46.0439%;" /><col style="width: 26.1664%;" /></colgroup>
<tbody>
<tr>
<th style="text-align: center;">
<p>Поле</p></th>
<th style="text-align: center;">
<p>Тип</p></th>
<th style="text-align: center;">
<p>Описание</p></th>
<th style="text-align: center;">
<p>Пример значения</p></th></tr>
<tr>
<td>
<p>event_id</p></td>
<td>number</td>
<td>303</td>
<td><br /></td></tr>
<tr>
<td>
<p>event_type</p></td>
<td><span style="color: rgb(23,43,77);text-decoration: none;"><span style="color: rgb(23,43,77);">string</span></span></td>
<td>ContainerInfo</td>
<td><br /></td></tr>
<tr>
<td>
<p>event_type_vendor</p></td>
<td><span style="color: rgb(23,43,77);text-decoration: none;"><span style="color: rgb(23,43,77);">string</span></span></td>
<td>
<p><span style="color: rgb(23,43,77);">DockerContainerStoppedFound</span></p></td>
<td><br /></td></tr>
<tr>
<td>
<p>event_*</p>
<p>rule_*</p></td>
<td><a href="#EventFields" rel="nofollow">EventFields</a></td>
<td>Набор полей, описывающих служебные атрибуты события</td>
<td><br /></td></tr>
<tr>
<td>dev_*</td>
<td><a href="#DeviceFields" rel="nofollow">DeviceFields</a></td>
<td>Набор полей, описывающих хост, с которого было получено событие.</td>
<td><br /></td></tr>
<tr>
<td>
<p>sensor_*</p>
<p>customer_*</p></td>
<td><a href="#SensorFields" rel="nofollow">SensorFields</a></td>
<td>Набор полей, описывающих агент, выполнивший генерацию события, и использованную конфигурацию.</td>
<td><br /></td></tr>
<tr>
<td>inventory_*</td>
<td><a href="#InventoryFields" rel="nofollow">InventoryFields</a></td>
<td>Набор полей, описывающих параметры группы инвентаризации конфигурационного файла агента, на базе которой был выполнен сбор инвентаризационных данных.</td>
<td><br /></td></tr>
<tr>
<td>
<p>container_*</p></td>
<td>
<p><span style="color: rgb(23,43,77);"><a href="#ContainerFileds" rel="nofollow">ContainerFileds</a></span></p></td>
<td>
<p>Базовый набор атрибутов контейнера</p></td>
<td>
<p><br /></p></td></tr>
<tr>
<td>
<p>container_runtime</p></td>
<td>
<p><span style="color: rgb(23,43,77);">string</span></p></td>
<td>
<p>Используемая система контейнеризации - в данном событии всегда docker</p></td>
<td>
<p>docker</p></td></tr>
<tr>
<td>
<p>container_state</p></td>
<td>
<p><span style="color: rgb(23,43,77);">string</span></p></td>
<td>
<p>Состояние контейнера. В данном событии всегда принимает значение exited</p></td>
<td>
<p>exited</p></td></tr></tbody></table>
<h2>ContainerRuntimeInfo</h2>
<p>Событие содержит информацию о системе контейнеризации, используемой на хосте. На текущий момент событие поддерживается только для Docker и представляет собой вывод команды &quot;docker info&quot;</p>
<table class="fixed-width wrapped" style="width: 66.4568%;">
<thead>
<tr>
<th style="text-align: center;">
<p>Поле</p></th>
<th style="text-align: center;">
<p>Тип</p></th>
<th style="text-align: center;">
<p>Описание</p></th>
<th style="text-align: center;">
<p>Пример значения</p></th></tr></thead><colgroup><col style="width: 9.87817%;" /><col style="width: 8.05142%;" /><col style="width: 47.2936%;" /><col style="width: 34.7767%;" /></colgroup>
<tbody>
<tr>
<td style="text-align: left;">
<p>event_id</p></td>
<td style="text-align: left;">number</td>
<td style="text-align: left;">162</td>
<td style="text-align: left;"><br /></td></tr>
<tr>
<td style="text-align: left;">
<p>event_type</p></td>
<td style="text-align: left;"><span style="color: rgb(23,43,77);text-decoration: none;"><span style="color: rgb(23,43,77);">string</span></span></td>
<td style="text-align: left;">ContainerRuntimeInfo</td>
<td style="text-align: left;"><br /></td></tr>
<tr>
<td style="text-align: left;">
<p>event_type_vendor</p></td>
<td style="text-align: left;"><span style="color: rgb(23,43,77);text-decoration: none;"><span style="color: rgb(23,43,77);">string</span></span></td>
<td style="text-align: left;">CommandOutput</td>
<td style="text-align: left;"><br /></td></tr>
<tr>
<td style="text-align: left;">
<p>event_*</p>
<p>rule_*</p></td>
<td style="text-align: left;"><a href="#EventFields" rel="nofollow">EventFields</a></td>
<td style="text-align: left;">Набор полей, описывающих служебные атрибуты события</td>
<td style="text-align: left;"><br /></td></tr>
<tr>
<td style="text-align: left;">dev_*</td>
<td style="text-align: left;"><a href="#DeviceFields" rel="nofollow">DeviceFields</a></td>
<td style="text-align: left;">Набор полей, описывающих хост, с которого было получено событие.</td>
<td style="text-align: left;"><br /></td></tr>
<tr>
<td style="text-align: left;">
<p>sensor_*</p>
<p>customer_*</p></td>
<td style="text-align: left;"><a href="#SensorFields" rel="nofollow">SensorFields</a></td>
<td style="text-align: left;">Набор полей, описывающих агент, выполнивший генерацию события, и использованную конфигурацию.</td>
<td style="text-align: left;"><br /></td></tr>
<tr>
<td style="text-align: left;">inventory_*</td>
<td style="text-align: left;"><a href="#InventoryFields" rel="nofollow">InventoryFields</a></td>
<td style="text-align: left;">Набор полей, описывающих параметры группы инвентаризации конфигурационного файла агента, на базе которой был выполнен сбор инвентаризационных данных.</td>
<td style="text-align: left;"><br /></td></tr>
<tr>
<td style="text-align: left;">
<p>proc_cmdline</p></td>
<td style="text-align: left;">string</td>
<td style="text-align: left;">Выполненная командная строка, инициировавшая генерацию события.</td>
<td style="text-align: left;">docker info</td></tr>
<tr>
<td style="text-align: left;">
<p>script_text</p></td>
<td style="text-align: left;">string</td>
<td style="text-align: left;">
<p>Вывод команды &quot;docker info&quot;</p></td>
<td style="text-align: left;">
<p class="p1"><span class="s1">Client:</span></p>
<p class="p1"><span class="s1">Context:&nbsp; &nbsp; default</span></p>
<p class="p1"><span class="s1">Debug Mode: false</span></p>
<p class="p1"><span class="s1">Plugins:</span></p>
<p class="p1"><span class="s1">&nbsp; app: Docker App (Docker Inc., v0.9.1-beta3)</span></p>
<p class="p1"><span class="s1">&nbsp; buildx: Build with BuildKit (Docker Inc., v0.5.1-docker)</span></p>
<p class="p1"><span class="s1">&nbsp; scan: Docker Scan (Docker Inc., v0.7.0)</span></p>
<p class="p2"><br /></p>
<p class="p1"><span class="s1">Server:</span></p>
<p class="p1"><span class="s1">Containers: 20</span></p>
<p class="p1"><span class="s1">&nbsp; Running: 1</span></p>
<p class="p1"><span class="s1">&nbsp; Paused: 0</span></p>
<p class="p1"><span class="s1">&nbsp; Stopped: 19</span></p>
<p class="p1"><span class="s1">Images: 4</span></p>
<p class="p1"><span class="s1">Server Version: 20.10.6</span></p>
<p class="p1"><span class="s1">...</span></p></td></tr>
<tr>
<td style="text-align: left;">
<p>op_status</p></td>
<td style="text-align: left;"><span style="color: rgb(23,43,77);">number</span></td>
<td style="text-align: left;">
<p>Код выхода командной строки.</p>
<p>(предупреждение) В случае, если выполнение команды было завершено по тайм-ауту (параметр конфигурации timeout), поле принимает значение -1, а к набору событий будет добавлено еще 1 событие, содержащее сообщение о принудительном завершении команды.</p></td>
<td style="text-align: left;">0</td></tr>
<tr>
<td style="text-align: left;">
<p>event_part</p></td>
<td style="text-align: left;"><span style="color: rgb(23,43,77);">number</span></td>
<td style="text-align: left;">
<p>Номер очередной части вывода команды.</p>
<p>Нумерация начинается с 1 и заканчивается event_parts.</p></td>
<td style="text-align: left;">1</td></tr>
<tr>
<td style="text-align: left;">
<p>event_parts</p></td>
<td style="text-align: left;"><span style="color: rgb(23,43,77);">number</span></td>
<td style="text-align: left;">
<p><span style="color: rgb(23,43,77);">Общее число частей в выводе команды.</span></p></td>
<td style="text-align: left;">1</td></tr>
<tr>
<td style="text-align: left;">
<p>container_runtime</p></td>
<td style="text-align: left;">string</td>
<td style="text-align: left;">
<p style="text-align: left;"><span style="color: rgb(23,43,77);">Название используемой системы контейнеризации. Возможные значения:</span></p>
<ul style="text-align: left;">
<li><span style="color: rgb(23,43,77);">docker</span></li></ul></td>
<td style="text-align: left;">docker</td></tr></tbody></table>
<h2>ContainerImageInfo</h2>
<p>Событие содержит информацию об образе контейнера, обнаруженном на хосте. На текущий момент событие поддерживается только для Docker и <span style="color: rgb(23,43,77);">основано на выводе команды &quot;docker image ls -a&quot;, каждое событие представляет собой отдельную строку из вывода docker image.</span></p>
<table class="fixed-width wrapped" style="width: 66.277%;">
<thead>
<tr>
<th style="text-align: center;">
<p>Поле</p></th>
<th style="text-align: center;">
<p>Тип</p></th>
<th style="text-align: center;">
<p>Описание</p></th>
<th style="text-align: center;">
<p>Пример значения</p></th></tr></thead><colgroup><col style="width: 12.6866%;" /><col style="width: 8.07327%;" /><col style="width: 44.7761%;" /><col style="width: 34.4641%;" /></colgroup>
<tbody>
<tr>
<td style="text-align: left;">
<p>event_id</p></td>
<td style="text-align: left;">number</td>
<td style="text-align: left;">162</td>
<td style="text-align: left;"><br /></td></tr>
<tr>
<td style="text-align: left;">
<p>event_type</p></td>
<td style="text-align: left;"><span style="color: rgb(23,43,77);text-decoration: none;"><span style="color: rgb(23,43,77);">string</span></span></td>
<td style="text-align: left;">ContainerImageInfo</td>
<td style="text-align: left;"><br /></td></tr>
<tr>
<td style="text-align: left;">
<p>event_type_vendor</p></td>
<td style="text-align: left;"><span style="color: rgb(23,43,77);text-decoration: none;"><span style="color: rgb(23,43,77);">string</span></span></td>
<td style="text-align: left;">CommandOutput</td>
<td style="text-align: left;"><br /></td></tr>
<tr>
<td style="text-align: left;">
<p>event_*</p>
<p>rule_*</p></td>
<td style="text-align: left;"><a href="#EventFields" rel="nofollow">EventFields</a></td>
<td style="text-align: left;">Набор полей, описывающих служебные атрибуты события</td>
<td style="text-align: left;"><br /></td></tr>
<tr>
<td style="text-align: left;">dev_*</td>
<td style="text-align: left;"><a rel="nofollow" href="#DeviceFields">DeviceFields</a></td>
<td style="text-align: left;">Набор полей, описывающих хост, с которого было получено событие.</td>
<td style="text-align: left;"><br /></td></tr>
<tr>
<td style="text-align: left;">
<p>sensor_*</p>
<p>customer_*</p></td>
<td style="text-align: left;"><a href="#SensorFields" rel="nofollow">SensorFields</a></td>
<td style="text-align: left;">Набор полей, описывающих агент, выполнивший генерацию события, и использованную конфигурацию.</td>
<td style="text-align: left;"><br /></td></tr>
<tr>
<td style="text-align: left;">inventory_*</td>
<td style="text-align: left;"><a rel="nofollow" href="#InventoryFields">InventoryFields</a></td>
<td style="text-align: left;">Набор полей, описывающих параметры группы инвентаризации конфигурационного файла агента, на базе которой был выполнен сбор инвентаризационных данных.</td>
<td style="text-align: left;"><br /></td></tr>
<tr>
<td style="text-align: left;">
<p>proc_cmdline</p></td>
<td style="text-align: left;">string</td>
<td style="text-align: left;">Выполненная командная строка, инициировавшая генерацию события.</td>
<td style="text-align: left;">type -p docker &gt; /dev/null &amp;&amp; `type -p docker` image ls -a</td></tr>
<tr>
<td style="text-align: left;">
<p>script_text</p></td>
<td style="text-align: left;">string</td>
<td style="text-align: left;">
<p>Одна строка из вывода команды &quot;docker image ls -a&quot;. Формат:</p>
<p class="p1"><span class="s1">REPOSITORY &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; TAG &nbsp; &nbsp; &nbsp; IMAGE ID &nbsp; &nbsp; &nbsp; CREATED &nbsp; &nbsp; &nbsp; SIZE</span></p></td>
<td style="text-align: left;">
<p class="p1"><span class="s1">ubuntu &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; latest&nbsp; &nbsp; 7e0aa2d69a15 &nbsp; 2 years ago &nbsp; 72.7MB</span></p></td></tr>
<tr>
<td style="text-align: left;">
<p>op_status</p></td>
<td style="text-align: left;"><span style="color: rgb(23,43,77);">number</span></td>
<td style="text-align: left;">
<p>Код выхода командной строки.</p>
<p>(предупреждение) В случае, если выполнение команды было завершено по тайм-ауту (параметр конфигурации timeout), поле принимает значение -1, а к набору событий будет добавлено еще 1 событие, содержащее сообщение о принудительном завершении команды.</p></td>
<td style="text-align: left;">0</td></tr>
<tr>
<td style="text-align: left;">
<p>event_part</p></td>
<td style="text-align: left;"><span style="color: rgb(23,43,77);">number</span></td>
<td style="text-align: left;">
<p>Номер очередной части вывода команды.</p>
<p>Нумерация начинается с 1 и заканчивается event_parts.</p></td>
<td style="text-align: left;">8</td></tr>
<tr>
<td style="text-align: left;">
<p>event_parts</p></td>
<td style="text-align: left;"><span style="color: rgb(23,43,77);">number</span></td>
<td style="text-align: left;">
<p><span style="color: rgb(23,43,77);">Общее число частей в выводе команды.</span></p></td>
<td style="text-align: left;">15</td></tr>
<tr>
<td style="text-align: left;">
<p>container_runtime</p></td>
<td style="text-align: left;">string</td>
<td style="text-align: left;">
<p style="text-align: left;"><span style="color: rgb(23,43,77);">Название используемой системы контейнеризации. Возможные значения:</span></p>
<ul style="text-align: left;">
<li><span style="color: rgb(23,43,77);">docker</span></li></ul></td>
<td style="text-align: left;">docker</td></tr></tbody></table>
<h2>K8SPodInfo</h2>
<p>Событие содержит информацию о Kubernetes pod, обнаруженном на хосте. На текущий момент событие основано на выводе команды &quot;kubectl get pods -A&quot;, <span style="color: rgb(23,43,77);">каждое событие представляет собой отдельную строку из вывода kubectl.</span></p>
<table class="fixed-width wrapped">
<thead>
<tr>
<th style="text-align: center;">
<p>Поле</p></th>
<th style="text-align: center;">
<p>Тип</p></th>
<th style="text-align: center;">
<p>Описание</p></th>
<th style="text-align: center;">
<p>Пример значения</p></th></tr></thead><colgroup><col style="width: 145.594px;" /><col style="width: 118.729px;" /><col style="width: 492.979px;" /><col style="width: 583.802px;" /></colgroup>
<tbody>
<tr>
<td style="text-align: left;">
<p>event_id</p></td>
<td style="text-align: left;">number</td>
<td style="text-align: left;">162</td>
<td style="text-align: left;"><br /></td></tr>
<tr>
<td style="text-align: left;">
<p>event_type</p></td>
<td style="text-align: left;"><span style="color: rgb(23,43,77);text-decoration: none;"><span style="color: rgb(23,43,77);">string</span></span></td>
<td style="text-align: left;">K8SPodInfo</td>
<td style="text-align: left;"><br /></td></tr>
<tr>
<td style="text-align: left;">
<p>event_type_vendor</p></td>
<td style="text-align: left;"><span style="color: rgb(23,43,77);text-decoration: none;"><span style="color: rgb(23,43,77);">string</span></span></td>
<td style="text-align: left;">CommandOutput</td>
<td style="text-align: left;"><br /></td></tr>
<tr>
<td style="text-align: left;">
<p>event_*</p>
<p>rule_*</p></td>
<td style="text-align: left;"><a rel="nofollow" href="#EventFields">EventFields</a></td>
<td style="text-align: left;">Набор полей, описывающих служебные атрибуты события</td>
<td style="text-align: left;"><br /></td></tr>
<tr>
<td style="text-align: left;">dev_*</td>
<td style="text-align: left;"><a href="#DeviceFields" rel="nofollow">DeviceFields</a></td>
<td style="text-align: left;">Набор полей, описывающих хост, с которого было получено событие.</td>
<td style="text-align: left;"><br /></td></tr>
<tr>
<td style="text-align: left;">
<p>sensor_*</p>
<p>customer_*</p></td>
<td style="text-align: left;"><a rel="nofollow" href="#SensorFields">SensorFields</a></td>
<td style="text-align: left;">Набор полей, описывающих агент, выполнивший генерацию события, и использованную конфигурацию.</td>
<td style="text-align: left;"><br /></td></tr>
<tr>
<td style="text-align: left;">inventory_*</td>
<td style="text-align: left;"><a rel="nofollow" href="#InventoryFields">InventoryFields</a></td>
<td style="text-align: left;">Набор полей, описывающих параметры группы инвентаризации конфигурационного файла агента, на базе которой был выполнен сбор инвентаризационных данных.</td>
<td style="text-align: left;"><br /></td></tr>
<tr>
<td style="text-align: left;">
<p>proc_cmdline</p></td>
<td style="text-align: left;">string</td>
<td style="text-align: left;">Выполненная командная строка, инициировавшая генерацию события.</td>
<td style="text-align: left;">kubectl get pods -A</td></tr>
<tr>
<td style="text-align: left;">
<p>script_text</p></td>
<td style="text-align: left;">string</td>
<td style="text-align: left;">
<p>Одна строка из вывода команды &quot;kubectl get pods -A&quot;.</p></td>
<td style="text-align: left;">argocd &nbsp; &nbsp; &nbsp; &nbsp;argocd-application-controller-0 &nbsp; &nbsp; &nbsp; &nbsp;1/1 &nbsp; &nbsp; &nbsp; &nbsp;Running &nbsp; &nbsp; &nbsp; &nbsp;0 &nbsp; &nbsp; &nbsp; &nbsp;180d</td></tr>
<tr>
<td style="text-align: left;">
<p>op_status</p></td>
<td style="text-align: left;"><span style="color: rgb(23,43,77);">number</span></td>
<td style="text-align: left;">
<p>Код выхода командной строки.</p>
<p>(предупреждение) В случае, если выполнение команды было завершено по тайм-ауту (параметр конфигурации timeout), поле принимает значение -1, а к набору событий будет добавлено еще 1 событие, содержащее сообщение о принудительном завершении команды.</p></td>
<td style="text-align: left;">0</td></tr>
<tr>
<td style="text-align: left;">
<p>event_part</p></td>
<td style="text-align: left;"><span style="color: rgb(23,43,77);">number</span></td>
<td style="text-align: left;">
<p>Номер очередной части вывода команды.</p>
<p>Нумерация начинается с 1 и заканчивается event_parts.</p></td>
<td style="text-align: left;">8</td></tr>
<tr>
<td style="text-align: left;">
<p>event_parts</p></td>
<td style="text-align: left;"><span style="color: rgb(23,43,77);">number</span></td>
<td style="text-align: left;">
<p><span style="color: rgb(23,43,77);">Общее число частей в выводе команды.</span></p></td>
<td style="text-align: left;">15</td></tr></tbody></table>
<h1><span style="font-size: 24.0px;letter-spacing: -0.01em;">Инвентаризация сетевых подключений</span></h1>
<h2 class="auto-cursor-target">NetworkPortOpenInfo</h2>
<p>Данное событие генерируется на открытый порт, обнаруженный в ходе сбора данных</p>
<table class="fixed-width wrapped" style="width: 77.1238%;"><colgroup><col style="width: 14.0048%;" /><col style="width: 12.6672%;" /><col style="width: 34.8545%;" /><col style="width: 38.3949%;" /></colgroup>
<tbody>
<tr>
<th style="text-align: center;">
<p>Поле</p></th>
<th style="text-align: center;">
<p>Тип</p></th>
<th style="text-align: center;">
<p>Описание</p></th>
<th style="text-align: center;">
<p>Пример значения</p></th></tr>
<tr>
<td>
<p>event_id</p></td>
<td>number</td>
<td>
<p>77</p></td>
<td><br /></td></tr>
<tr>
<td>
<p>event_type</p></td>
<td><span style="color: rgb(23,43,77);text-decoration: none;"><span style="color: rgb(23,43,77);">string</span></span></td>
<td>NetworkPortOpenInfo</td>
<td><br /></td></tr>
<tr>
<td>
<p>event_type_vendor</p></td>
<td><span style="color: rgb(23,43,77);text-decoration: none;"><span style="color: rgb(23,43,77);">string</span></span></td>
<td>
<p>NetworkOpenPortFound</p></td>
<td><br /></td></tr>
<tr>
<td>
<p>event_*</p>
<p>rule_*</p></td>
<td><a href="#EventFields" rel="nofollow">EventFields</a></td>
<td>Набор полей, описывающих служебные атрибуты события</td>
<td><br /></td></tr>
<tr>
<td>dev_*</td>
<td><a href="#DeviceFields" rel="nofollow">DeviceFields</a></td>
<td>Набор полей, описывающих хост, с которого было получено событие.</td>
<td><br /></td></tr>
<tr>
<td>
<p>sensor_*</p>
<p>customer_*</p></td>
<td><a href="#SensorFields" rel="nofollow">SensorFields</a></td>
<td>Набор полей, описывающих агент, выполнивший генерацию события, и использованную конфигурацию.</td>
<td><br /></td></tr>
<tr>
<td>inventory_*</td>
<td><a href="#InventoryFields" rel="nofollow">InventoryFields</a></td>
<td>Набор полей, описывающих параметры группы инвентаризации конфигурационного файла агента, на базе которой был выполнен сбор инвентаризационных данных.</td>
<td><br /></td></tr>
<tr>
<td>
<p>proc_</p></td>
<td>
<p><span style="color: rgb(23,43,77);"><a href="#ProcessFields" rel="nofollow">ProcessFields</a></span></p></td>
<td>
<p><span style="color: rgb(23,43,77);">Набор полей, описывающих процесс-владелец сетевого открытого порта</span></p></td>
<td>
<p><br /></p></td></tr>
<tr>
<td>
<p>proc_p_*</p></td>
<td>
<p><span style="color: rgb(23,43,77);"><a href="#ParentProcessFields" rel="nofollow">ParentProcessFields</a></span></p></td>
<td>
<p><span style="color: rgb(23,43,77);">Набор полей, описывающих родителя процесса-владельца</span></p></td>
<td>
<p><br /></p></td></tr>
<tr>
<td>
<p>net_is_ipv6</p></td>
<td>bool</td>
<td>Признак того, что порт открыт на IPv6 интерфейсе</td>
<td>false</td></tr>
<tr>
<td>
<p>net_proto</p></td>
<td>
<p>string</p></td>
<td>
<p>Сетевой протокол, соответствующий открытому порту.</p>
<p>Возможные значения:</p>
<ul>
<li>TCP</li>
<li>UDP</li></ul></td>
<td>
<p>TCP</p></td></tr>
<tr>
<td>
<p>net_src_ipv4</p></td>
<td>
<p><span style="color: rgb(23,43,77);">string</span></p></td>
<td>
<p><span style="color: rgb(23,43,77);">IPv4-адрес интерфейса, на котором открыт описываемый порт</span></p></td>
<td>
<p>10.3.132.73</p></td></tr>
<tr>
<td>
<p>net_src_ipv6</p></td>
<td>
<p><span style="color: rgb(23,43,77);">string</span></p></td>
<td>
<p><span style="color: rgb(23,43,77);">IPv6-адрес интерфейса, на котором открыт описываемый порт</span></p></td>
<td>
<p>fe80::ecee:eeff:feee:eeee</p></td></tr>
<tr>
<td>
<p>net_src_port</p></td>
<td>
<p><span style="color: rgb(23,43,77);">number</span></p></td>
<td>
<p><span style="color: rgb(23,43,77);">Номер открытого порта</span></p></td>
<td>
<p>22</p></td></tr></tbody></table>
<h2 class="auto-cursor-target">NetworkConnectionInfo</h2>
<p>Данное событие генерируется на открытое сетевое соединение, обнаруженное в ходе сбора данных</p>
<table class="fixed-width wrapped" style="width: 76.8204%;"><colgroup><col style="width: 14.6919%;" /><col style="width: 13.4281%;" /><col style="width: 33.7283%;" /><col style="width: 38.0726%;" /></colgroup>
<tbody>
<tr>
<th style="text-align: center;">
<p>Поле</p></th>
<th style="text-align: center;">
<p>Тип</p></th>
<th style="text-align: center;">
<p>Описание</p></th>
<th style="text-align: center;">
<p>Пример значения</p></th></tr>
<tr>
<td>
<p>event_id</p></td>
<td>number</td>
<td>
<p>76</p></td>
<td><br /></td></tr>
<tr>
<td>
<p>event_type</p></td>
<td><span style="color: rgb(23,43,77);text-decoration: none;"><span style="color: rgb(23,43,77);">string</span></span></td>
<td>NetworkConnectionInfo</td>
<td><br /></td></tr>
<tr>
<td>
<p>event_type_vendor</p></td>
<td><span style="color: rgb(23,43,77);text-decoration: none;"><span style="color: rgb(23,43,77);">string</span></span></td>
<td>
<p>NetworkConnectionFound</p></td>
<td><br /></td></tr>
<tr>
<td>
<p>event_*</p>
<p>rule_*</p></td>
<td><a href="#EventFields" rel="nofollow">EventFields</a></td>
<td>Набор полей, описывающих служебные атрибуты события</td>
<td><br /></td></tr>
<tr>
<td>dev_*</td>
<td><a href="#DeviceFields" rel="nofollow">DeviceFields</a></td>
<td>Набор полей, описывающих хост, с которого было получено событие.</td>
<td><br /></td></tr>
<tr>
<td>
<p>sensor_*</p>
<p>customer_*</p></td>
<td><a href="#SensorFields" rel="nofollow">SensorFields</a></td>
<td>Набор полей, описывающих агент, выполнивший генерацию события, и использованную конфигурацию.</td>
<td><br /></td></tr>
<tr>
<td>inventory_*</td>
<td><a href="#InventoryFields" rel="nofollow">InventoryFields</a></td>
<td>Набор полей, описывающих параметры группы инвентаризации конфигурационного файла агента, на базе которой был выполнен сбор инвентаризационных данных.</td>
<td><br /></td></tr>
<tr>
<td>
<p>proc_</p></td>
<td>
<p><span style="color: rgb(23,43,77);"><a href="#ProcessFields" rel="nofollow">ProcessFields</a></span></p></td>
<td>
<p><span style="color: rgb(23,43,77);">Набор полей, описывающих процесс-владелец сетевого подключения</span></p></td>
<td>
<p><br /></p></td></tr>
<tr>
<td>
<p>proc_p_*</p></td>
<td>
<p><span style="color: rgb(23,43,77);"><a href="#ParentProcessFields" rel="nofollow">ParentProcessFields</a></span></p></td>
<td>
<p><span style="color: rgb(23,43,77);">Набор полей, описывающих родителя процесса-владельца сетевого подключения</span></p></td>
<td>
<p><br /></p></td></tr>
<tr>
<td>
<p>net_*</p></td>
<td><a href="#NetworkConnectionFields" rel="nofollow">NetworkConnectionFields</a></td>
<td>Набор полей, описывающих сетевое подключение</td>
<td><br /></td></tr></tbody></table>
<h1 class="auto-cursor-target">Инвентаризация сетевой конфигурации системы</h1>
<h2 class="auto-cursor-target">NetworkInterfaceInfo</h2>
<p>Данное событие генерируется при инвентаризации сетевых интерфейсов хоста.</p>
<table class="fixed-width wrapped" style="width: 72.482%;"><colgroup><col style="width: 12.1588%;" /><col style="width: 13.1513%;" /><col style="width: 35.67%;" /><col style="width: 39.0198%;" /></colgroup>
<tbody>
<tr>
<th style="text-align: center;">
<p>Поле</p></th>
<th style="text-align: center;">
<p>Тип</p></th>
<th style="text-align: center;">
<p>Описание</p></th>
<th style="text-align: center;">
<p>Пример значения</p></th></tr>
<tr>
<td>
<p>event_id</p></td>
<td>number</td>
<td>
<p>84</p></td>
<td><br /></td></tr>
<tr>
<td>
<p>event_type</p></td>
<td><span style="color: rgb(23,43,77);text-decoration: none;"><span style="color: rgb(23,43,77);">string</span></span></td>
<td>NetworkInterfaceInfo</td>
<td><br /></td></tr>
<tr>
<td>
<p>event_type_vendor</p></td>
<td><span style="color: rgb(23,43,77);text-decoration: none;"><span style="color: rgb(23,43,77);">string</span></span></td>
<td>
<p>NetworkInterfaceFound</p></td>
<td><br /></td></tr>
<tr>
<td>
<p>event_*</p>
<p>rule_*</p></td>
<td><a href="#EventFields" rel="nofollow">EventFields</a></td>
<td>Набор полей, описывающих служебные атрибуты события</td>
<td><br /></td></tr>
<tr>
<td>dev_*</td>
<td><a href="#DeviceFields" rel="nofollow">DeviceFields</a></td>
<td>Набор полей, описывающих хост, с которого было получено событие.</td>
<td><br /></td></tr>
<tr>
<td>
<p>sensor_*</p>
<p>customer_*</p></td>
<td><a href="#SensorFields" rel="nofollow">SensorFields</a></td>
<td>Набор полей, описывающих агент, выполнивший генерацию события, и использованную конфигурацию.</td>
<td><br /></td></tr>
<tr>
<td>inventory_*</td>
<td><a href="#InventoryFields" rel="nofollow">InventoryFields</a></td>
<td>Набор полей, описывающих параметры группы инвентаризации конфигурационного файла агента, на базе которой был выполнен сбор инвентаризационных данных.</td>
<td><br /></td></tr>
<tr>
<td>dev_iface</td>
<td>string</td>
<td><span style="color: rgb(23,43,77);">Имя сетевого интерфейса.</span></td>
<td>eth0</td></tr>
<tr>
<td>
<p>dev_iface_ispromiscuous</p></td>
<td>bool</td>
<td>Флаг наличия подключения интерфейса к среде передачи.</td>
<td>false</td></tr>
<tr>
<td>
<p>dev_iface_isconnected</p></td>
<td>bool</td>
<td>Флаг наличия подключения интерфейса к среде передачи.</td>
<td>false</td></tr>
<tr>
<td>
<p>dev_iface_isphysical</p></td>
<td>bool</td>
<td>Флаг того, что интерфейс является физическим ((информация) не логический, такой как VPN, Bridge, VLAN, Alias,...).</td>
<td>true</td></tr>
<tr>
<td>
<p>dev_iface_isdynamic</p></td>
<td>bool</td>
<td>Получен-ли адрес динамически</td>
<td>true</td></tr>
<tr>
<td>
<p>dev_iface_isup</p></td>
<td>bool</td>
<td>Флаг наличия подключения интерфейса к среде передачи.</td>
<td>true</td></tr>
<tr>
<td>
<p>dev_iface_ssid</p></td>
<td>string</td>
<td>MAC-адрес беспроводной точки доступа.</td>
<td>00:0с:86:5s:9d:45:26</td></tr>
<tr>
<td>
<p>dev_iface_bssid</p></td>
<td>string</td>
<td>Имя беспроводной точки доступа.</td>
<td>RMC9997WIFI</td></tr>
<tr>
<td>
<p>dev_iface_speed</p></td>
<td>number</td>
<td>Скорость интерфейса (Мегабиты в секунду).</td>
<td>1000</td></tr>
<tr>
<td>
<p>dev_iface_mac</p></td>
<td>string</td>
<td><span style="color: rgb(23,43,77);">Мак адрес сетевого интерфейса.</span><span style="color: rgb(23,43,77);">Маска подсети.</span></td>
<td><span style="color: rgb(23,43,77);">08:00:27:47:d2:4e</span></td></tr>
<tr>
<td>
<p>dev_iface_mtu</p></td>
<td>number</td>
<td>Максимальный размер пакета в байтах.</td>
<td>1500</td></tr>
<tr>
<td>
<p>dev_iface_rx_bytes</p></td>
<td>number</td>
<td>Объем <span style="color: rgb(23,43,77);">полученных </span>пакетов в байтах.</td>
<td>45000</td></tr>
<tr>
<td>
<p>dev_iface_rx_dropped</p></td>
<td>number</td>
<td><span style="color: rgb(23,43,77);">Количество отброшенных пакетов при получении</span></td>
<td>100</td></tr>
<tr>
<td>
<p>dev_iface_rx_errors</p></td>
<td>number</td>
<td>Количество <span style="color: rgb(23,43,77);">полученных </span>пакетов с ошибкой.</td>
<td>34</td></tr>
<tr>
<td>
<p>dev_iface_rx_packets</p></td>
<td>number</td>
<td><span style="color: rgb(23,43,77);">Количество полученных пакетов.</span></td>
<td>1000</td></tr>
<tr>
<td>
<p>dev_iface_tx_bytes</p></td>
<td>number</td>
<td>Объем <span style="color: rgb(23,43,77);">отправленных</span><span style="color: rgb(23,43,77);">&nbsp;</span>пакетов в байтах.</td>
<td>45000</td></tr>
<tr>
<td>
<p>dev_iface_tx_dropped</p></td>
<td>number</td>
<td><span style="color: rgb(23,43,77);">Количество отброшенных пакетов при отправлении</span></td>
<td>100</td></tr>
<tr>
<td>
<p>dev_iface_tx_errors</p></td>
<td>number</td>
<td>Количество <span style="color: rgb(23,43,77);">отправленных</span><span style="color: rgb(23,43,77);">&nbsp;</span>пакетов с ошибкой.</td>
<td>34</td></tr>
<tr>
<td>
<p>dev_iface_tx_packets</p></td>
<td>number</td>
<td><span style="color: rgb(23,43,77);">Количество отправленных пакетов.</span></td>
<td>1000</td></tr>
<tr>
<td>
<p>dev_iface_type</p></td>
<td>string</td>
<td>
<p>Тип интерфейса:</p>
<ul>
<li>0 - Unknown - неизвестный сетевой интерфейс;</li>
<li>1 - Loopback - локальный сетевой интерфейс (интерфейс петли обратной связи lo);</li>
<li>2 - Wired - физически (проводом) подключенный сетевой интерфейс, например eth;</li>
<li>3 - Wireless - беспроводной сетевой интерфейс, например wlan.</li></ul></td>
<td><br /></td></tr>
<tr>
<td>
<p>dev_iface_ipv4_mask</p></td>
<td>string</td>
<td><span style="color: rgb(23,43,77);">Маска подсети.</span></td>
<td><span style="color: rgb(23,43,77);">255.255.255.0</span></td></tr>
<tr>
<td>
<p>dev_iface_ipv4</p></td>
<td>string</td>
<td><span style="color: rgb(23,43,77);">IPv4-адрес сетевого интерфейса.</span></td>
<td><br /></td></tr>
<tr>
<td>
<p>dev_iface_ipv6_mask</p></td>
<td>string</td>
<td><span style="color: rgb(23,43,77);">Маска подсети.</span></td>
<td><span style="color: rgb(23,43,77);">ffff:ffff:ffff:ffff:0000:0000:0000:0000</span></td></tr>
<tr>
<td>
<p>dev_iface_ipv6</p></td>
<td>string</td>
<td><span style="color: rgb(23,43,77);">IPv6-адрес сетевого интерфейса.</span></td>
<td><br /></td></tr></tbody></table>
<h2>NetworkRouteInfo</h2>
<p><span style="color: rgb(23,43,77);">Событие генерируется на каждый сетевой маршрут, обнаруженный в таблице маршрутизации хоста. На текущий момент событие формируется на базе вывода команды route, каждое событие представляет собой отдельную строку из вывода route.</span></p>
<table class="fixed-width wrapped" style="width: 75.1349%;">
<thead>
<tr>
<th style="text-align: center;">
<p>Поле</p></th>
<th style="text-align: center;">
<p>Тип</p></th>
<th style="text-align: center;">
<p>Описание</p></th>
<th style="text-align: center;">
<p>Пример значения</p></th></tr></thead><colgroup><col style="width: 11.8492%;" /><col style="width: 12.6272%;" /><col style="width: 39.7965%;" /><col style="width: 35.7271%;" /></colgroup>
<tbody>
<tr>
<td style="text-align: left;">
<p>event_id</p></td>
<td style="text-align: left;">number</td>
<td style="text-align: left;">162</td>
<td style="text-align: left;"><br /></td></tr>
<tr>
<td style="text-align: left;">
<p>event_type</p></td>
<td style="text-align: left;"><span style="color: rgb(23,43,77);text-decoration: none;"><span style="color: rgb(23,43,77);">string</span></span></td>
<td style="text-align: left;">NetworkRouteInfo</td>
<td style="text-align: left;"><br /></td></tr>
<tr>
<td style="text-align: left;">
<p>event_type_vendor</p></td>
<td style="text-align: left;"><span style="color: rgb(23,43,77);text-decoration: none;"><span style="color: rgb(23,43,77);">string</span></span></td>
<td style="text-align: left;">CommandOutput</td>
<td style="text-align: left;"><br /></td></tr>
<tr>
<td style="text-align: left;">
<p>event_*</p>
<p>rule_*</p></td>
<td style="text-align: left;"><a href="#EventFields">EventFields</a></td>
<td style="text-align: left;">Набор полей, описывающих служебные атрибуты события</td>
<td style="text-align: left;"><br /></td></tr>
<tr>
<td style="text-align: left;">dev_*</td>
<td style="text-align: left;"><a href="#DeviceFields">DeviceFields</a></td>
<td style="text-align: left;">Набор полей, описывающих хост, с которого было получено событие.</td>
<td style="text-align: left;"><br /></td></tr>
<tr>
<td style="text-align: left;">
<p>sensor_*</p>
<p>customer_*</p></td>
<td style="text-align: left;"><a href="#SensorFields">SensorFields</a></td>
<td style="text-align: left;">Набор полей, описывающих агент, выполнивший генерацию события, и использованную конфигурацию.</td>
<td style="text-align: left;"><br /></td></tr>
<tr>
<td style="text-align: left;">inventory_*</td>
<td style="text-align: left;"><a href="#InventoryFields">InventoryFields</a></td>
<td style="text-align: left;">
<p>Набор полей, описывающих параметры группы инвентаризации конфигурационного файла агента, на базе которой был выполнен сбор инвентаризационных данных.</p></td>
<td style="text-align: left;"><br /></td></tr>
<tr>
<td style="text-align: left;">
<p>net_route</p></td>
<td style="text-align: left;">string</td>
<td style="text-align: left;">
<p>Сетевой маршрут из таблицы маршрутизации - отдельная строка из вывода route. Формат:</p>
<p class="p1"><span class="s1">Destination &nbsp; &nbsp; Gateway &nbsp; &nbsp; &nbsp; &nbsp; Genmask &nbsp; &nbsp; &nbsp; &nbsp; Flags Metric Ref&nbsp; &nbsp; Use Iface</span></p></td>
<td style="text-align: left;">
<p class="p1"><span class="s1">10.3.132.0&nbsp; &nbsp; &nbsp; 0.0.0.0 &nbsp; &nbsp; &nbsp; &nbsp; 255.255.255.0 &nbsp; U &nbsp; &nbsp; 0&nbsp; &nbsp; &nbsp; 0&nbsp; &nbsp; &nbsp; &nbsp; 0 ens160</span></p></td></tr>
<tr>
<td style="text-align: left;">
<p>op_status</p></td>
<td style="text-align: left;"><span style="color: rgb(23,43,77);">number</span></td>
<td style="text-align: left;">
<p>Код выхода командной строки.</p>
<p>(предупреждение) В случае, если выполнение команды было завершено по тайм-ауту (параметр конфигурации timeout), поле принимает значение -1, а к набору событий будет добавлено еще 1 событие, содержащее сообщение о принудительном завершении команды.</p></td>
<td style="text-align: left;">0</td></tr>
<tr>
<td style="text-align: left;">
<p>event_part</p></td>
<td style="text-align: left;"><span style="color: rgb(23,43,77);">number</span></td>
<td style="text-align: left;">
<p>Номер очередной части вывода команды.</p>
<p>Нумерация начинается с 1 и заканчивается event_parts.</p></td>
<td style="text-align: left;">Порядковый номер маршрута</td></tr>
<tr>
<td style="text-align: left;">
<p>event_parts</p></td>
<td style="text-align: left;"><span style="color: rgb(23,43,77);">number</span></td>
<td style="text-align: left;">
<p><span style="color: rgb(23,43,77);">Общее число частей в выводе команды.</span></p></td>
<td style="text-align: left;">Общее количество маршрутов</td></tr></tbody></table>
<h2>NetworkARPInfo</h2>
<p><span style="color: rgb(23,43,77);">Данное событие генерируется на каждую запись, обнаруженную в ходе инвентаризации ARP-кеша хоста. На текущий момент событие основано на выводе команды &quot;arp -n&quot;, каждое событие представляет собой отдельную строку из вывода arp.</span></p>
<table class="fixed-width wrapped" style="width: 75.6745%;">
<thead>
<tr>
<th style="text-align: center;">
<p>Поле</p></th>
<th style="text-align: center;">
<p>Тип</p></th>
<th style="text-align: center;">
<p>Описание</p></th>
<th style="text-align: center;">
<p>Пример значения</p></th></tr></thead><colgroup><col style="width: 11.7053%;" /><col style="width: 12.656%;" /><col style="width: 39.3345%;" /><col style="width: 36.3043%;" /></colgroup>
<tbody>
<tr>
<td style="text-align: left;">
<p>event_id</p></td>
<td style="text-align: left;">number</td>
<td style="text-align: left;">162</td>
<td style="text-align: left;"><br /></td></tr>
<tr>
<td style="text-align: left;">
<p>event_type</p></td>
<td style="text-align: left;"><span style="color: rgb(23,43,77);text-decoration: none;"><span style="color: rgb(23,43,77);">string</span></span></td>
<td style="text-align: left;">NetworkARPInfo</td>
<td style="text-align: left;"><br /></td></tr>
<tr>
<td style="text-align: left;">
<p>event_type_vendor</p></td>
<td style="text-align: left;"><span style="color: rgb(23,43,77);text-decoration: none;"><span style="color: rgb(23,43,77);">string</span></span></td>
<td style="text-align: left;">CommandOutput</td>
<td style="text-align: left;"><br /></td></tr>
<tr>
<td style="text-align: left;">
<p>event_*</p>
<p>rule_*</p></td>
<td style="text-align: left;"><a href="#EventFields">EventFields</a></td>
<td style="text-align: left;">Набор полей, описывающих служебные атрибуты события</td>
<td style="text-align: left;"><br /></td></tr>
<tr>
<td style="text-align: left;">dev_*</td>
<td style="text-align: left;"><a href="#DeviceFields">DeviceFields</a></td>
<td style="text-align: left;">Набор полей, описывающих хост, с которого было получено событие.</td>
<td style="text-align: left;"><br /></td></tr>
<tr>
<td style="text-align: left;">
<p>sensor_*</p>
<p>customer_*</p></td>
<td style="text-align: left;"><a href="#SensorFields">SensorFields</a></td>
<td style="text-align: left;">Набор полей, описывающих агент, выполнивший генерацию события, и использованную конфигурацию.</td>
<td style="text-align: left;"><br /></td></tr>
<tr>
<td style="text-align: left;">inventory_*</td>
<td style="text-align: left;"><a href="#InventoryFields">InventoryFields</a></td>
<td style="text-align: left;">
<p>Набор полей, описывающих параметры группы инвентаризации конфигурационного файла агента, на базе которой был выполнен сбор инвентаризационных данных.</p></td>
<td style="text-align: left;"><br /></td></tr>
<tr>
<td style="text-align: left;">proc_cmdline</td>
<td style="text-align: left;">string</td>
<td style="text-align: left;">Выполненная командная строка, инициировавшая генерацию события.</td>
<td style="text-align: left;">arp -n</td></tr>
<tr>
<td style="text-align: left;">net_arp_entry</td>
<td style="text-align: left;">number</td>
<td style="text-align: left;">
<p>Запись в ARP-кеше - отдельная строка из вывода команды &quot;arp -n&quot;. Формат:</p>
<p><span class="s1">Address&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; HWtype&nbsp; HWaddress &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; Flags Mask&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; Iface</span></p></td>
<td style="text-align: left;">
<p class="p1"><span class="s1">10.3.132.61&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; ether &nbsp; 00:50:56:bd:28:39 &nbsp; C &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; ens160</span></p></td></tr>
<tr>
<td>
<p>op_status</p></td>
<td><span style="color: rgb(23,43,77);">number</span></td>
<td>
<p>Код выхода командной строки.</p>
<p>(предупреждение) В случае, если выполнение команды было завершено по тайм-ауту (параметр конфигурации timeout), поле принимает значение -1, а к набору событий будет добавлено еще 1 событие, содержащее сообщение о принудительном завершении команды.</p></td>
<td>0</td></tr>
<tr>
<td>
<p>event_part</p></td>
<td><span style="color: rgb(23,43,77);">number</span></td>
<td>
<p>Номер очередной части вывода команды.</p>
<p>Нумерация начинается с 1 и заканчивается event_parts.</p></td>
<td>8</td></tr>
<tr>
<td>
<p>event_parts</p></td>
<td><span style="color: rgb(23,43,77);">number</span></td>
<td>
<p><span style="color: rgb(23,43,77);">Общее число частей в выводе команды.</span></p></td>
<td>15</td></tr></tbody></table>
<h2>NetworkDNSInfo</h2>
<p><span style="color: rgb(23,43,77);">Данное событие генерируется при инвентаризации DNS-серверов, обнаруженных в файле resolv.conf. Каждое событие представляет собой отдельную запись из файла resolv.conf.</span></p>
<table class="fixed-width wrapped" style="width: 75.8543%;">
<thead>
<tr>
<th style="text-align: center;">
<p>Поле</p></th>
<th style="text-align: center;">
<p>Тип</p></th>
<th style="text-align: center;">
<p>Описание</p></th>
<th style="text-align: center;">
<p>Пример значения</p></th></tr></thead><colgroup><col style="width: 11.6182%;" /><col style="width: 13.3966%;" /><col style="width: 37.2852%;" /><col style="width: 37.6407%;" /></colgroup>
<tbody>
<tr>
<td style="text-align: left;">
<p>event_id</p></td>
<td style="text-align: left;">number</td>
<td style="text-align: left;">404</td>
<td style="text-align: left;"><br /></td></tr>
<tr>
<td style="text-align: left;">
<p>event_type</p></td>
<td style="text-align: left;"><span style="color: rgb(23,43,77);text-decoration: none;"><span style="color: rgb(23,43,77);">string</span></span></td>
<td style="text-align: left;">NetworkDNSInfo</td>
<td style="text-align: left;"><br /></td></tr>
<tr>
<td style="text-align: left;">
<p>event_type_vendor</p></td>
<td style="text-align: left;"><span style="color: rgb(23,43,77);text-decoration: none;"><span style="color: rgb(23,43,77);">string</span></span></td>
<td style="text-align: left;">LineInFileFound</td>
<td style="text-align: left;"><br /></td></tr>
<tr>
<td style="text-align: left;">
<p>event_*</p>
<p>rule_*</p></td>
<td style="text-align: left;"><a href="#EventFields">EventFields</a></td>
<td style="text-align: left;">Набор полей, описывающих служебные атрибуты события</td>
<td style="text-align: left;"><br /></td></tr>
<tr>
<td style="text-align: left;">dev_*</td>
<td style="text-align: left;"><a href="#DeviceFields">DeviceFields</a></td>
<td style="text-align: left;">Набор полей, описывающих хост, с которого было получено событие.</td>
<td style="text-align: left;"><br /></td></tr>
<tr>
<td style="text-align: left;">
<p>sensor_*</p>
<p>customer_*</p></td>
<td style="text-align: left;"><a href="#SensorFields">SensorFields</a></td>
<td style="text-align: left;">Набор полей, описывающих агент, выполнивший генерацию события, и использованную конфигурацию.</td>
<td style="text-align: left;"><br /></td></tr>
<tr>
<td style="text-align: left;">inventory_*</td>
<td style="text-align: left;"><a href="#InventoryFields">InventoryFields</a></td>
<td style="text-align: left;">
<p>Набор полей, описывающих параметры группы инвентаризации конфигурационного файла агента, на базе которой был выполнен сбор инвентаризационных данных.</p></td>
<td style="text-align: left;"><br /></td></tr>
<tr>
<td style="text-align: left;">file_path</td>
<td style="text-align: left;">string</td>
<td style="text-align: left;">Абсолютный путь к файлу resolv.conf, из которого получена информация</td>
<td style="text-align: left;">/etc/resolv.conf</td></tr>
<tr>
<td style="text-align: left;">file_line</td>
<td style="text-align: left;">number</td>
<td style="text-align: left;">
<p>Номер строки в файле resolv.conf</p></td>
<td style="text-align: left;">5</td></tr>
<tr>
<td style="text-align: left;">file_lines</td>
<td style="text-align: left;">number</td>
<td style="text-align: left;">
<p>Общее количество строк в файле resolv.conf</p></td>
<td style="text-align: left;">8</td></tr>
<tr>
<td style="text-align: left;">file_match</td>
<td style="text-align: left;">string</td>
<td style="text-align: left;">Содержимое строки из файла resolv.conf</td>
<td style="text-align: left;">
<p class="p1"><span class="s1">nameserver&nbsp; &nbsp; &nbsp; 10.3.105.4</span></p></td></tr></tbody></table>
<h2>NetworkHostsFileInfo</h2>
<p><span style="color: rgb(23,43,77);">Данное событие генерируется при инвентаризации записей из файла hosts, задающего статичное соответствие IP-адреса и имени. Каждое событие представляет собой отдельную запись из файла hosts.</span></p>
<table class="fixed-width wrapped" style="width: 75.6744%;">
<thead>
<tr>
<th style="text-align: center;">
<p>Поле</p></th>
<th style="text-align: center;">
<p>Тип</p></th>
<th style="text-align: center;">
<p>Описание</p></th>
<th style="text-align: center;">
<p>Пример значения</p></th></tr></thead><colgroup><col style="width: 11.7053%;" /><col style="width: 12.7748%;" /><col style="width: 38.1462%;" /><col style="width: 37.3143%;" /></colgroup>
<tbody>
<tr>
<td style="text-align: left;">
<p>event_id</p></td>
<td style="text-align: left;">number</td>
<td style="text-align: left;">404</td>
<td style="text-align: left;"><br /></td></tr>
<tr>
<td style="text-align: left;">
<p>event_type</p></td>
<td style="text-align: left;"><span style="color: rgb(23,43,77);text-decoration: none;"><span style="color: rgb(23,43,77);">string</span></span></td>
<td style="text-align: left;">NetworkHostsFileInfo</td>
<td style="text-align: left;"><br /></td></tr>
<tr>
<td style="text-align: left;">
<p>event_type_vendor</p></td>
<td style="text-align: left;"><span style="color: rgb(23,43,77);text-decoration: none;"><span style="color: rgb(23,43,77);">string</span></span></td>
<td style="text-align: left;">LineInFileFound</td>
<td style="text-align: left;"><br /></td></tr>
<tr>
<td style="text-align: left;">
<p>event_*</p>
<p>rule_*</p></td>
<td style="text-align: left;"><a href="#EventFields">EventFields</a></td>
<td style="text-align: left;">Набор полей, описывающих служебные атрибуты события</td>
<td style="text-align: left;"><br /></td></tr>
<tr>
<td style="text-align: left;">dev_*</td>
<td style="text-align: left;"><a href="#DeviceFields">DeviceFields</a></td>
<td style="text-align: left;">Набор полей, описывающих хост, с которого было получено событие.</td>
<td style="text-align: left;"><br /></td></tr>
<tr>
<td style="text-align: left;">
<p>sensor_*</p>
<p>customer_*</p></td>
<td style="text-align: left;"><a href="#SensorFields">SensorFields</a></td>
<td style="text-align: left;">Набор полей, описывающих агент, выполнивший генерацию события, и использованную конфигурацию.</td>
<td style="text-align: left;"><br /></td></tr>
<tr>
<td style="text-align: left;">inventory_*</td>
<td style="text-align: left;"><a href="#InventoryFields">InventoryFields</a></td>
<td style="text-align: left;">
<p>Набор полей, описывающих параметры группы инвентаризации конфигурационного файла агента, на базе которой был выполнен сбор инвентаризационных данных.</p></td>
<td style="text-align: left;"><br /></td></tr>
<tr>
<td style="text-align: left;">file_path</td>
<td style="text-align: left;">string</td>
<td style="text-align: left;">Абсолютный путь к файлу hosts, из которого получена запись</td>
<td style="text-align: left;">/etc/hosts</td></tr>
<tr>
<td style="text-align: left;">file_line</td>
<td style="text-align: left;">number</td>
<td style="text-align: left;">
<p>Номер строки в файле host, на базе которой сформировано событие</p></td>
<td style="text-align: left;">5</td></tr>
<tr>
<td style="text-align: left;">file_lines</td>
<td style="text-align: left;">number</td>
<td style="text-align: left;">
<p>Общее количество строк в файле hosts</p></td>
<td style="text-align: left;">8</td></tr>
<tr>
<td style="text-align: left;">file_match</td>
<td style="text-align: left;">string</td>
<td style="text-align: left;">Содержимое строки из файла hosts</td>
<td style="text-align: left;">
<p class="p1"><span class="s1">10.3.132.24<span class="Apple-tab-span"> </span>msk03-mdrdemo-linux-0 linux.demo.local</span></p></td></tr></tbody></table>
<h2>FWRuleInfo</h2>
<p><span style="color: rgb(23,43,77);">Инвентаризация правил iptables. Данное событие генерируется на каждое правило, обнаруженное в выводе команды iptables -S, каждое событие представляет собой отдельную строку из вывода команды.</span></p>
<table class="fixed-width wrapped" style="width: 75.8484%;">
<thead>
<tr>
<th style="text-align: center;">
<p>Поле</p></th>
<th style="text-align: center;">
<p>Тип</p></th>
<th style="text-align: center;">
<p>Описание</p></th>
<th style="text-align: center;">
<p>Пример значения</p></th></tr></thead><colgroup><col style="width: 11.5347%;" /><col style="width: 12.4909%;" /><col style="width: 38.0704%;" /><col style="width: 37.8443%;" /></colgroup>
<tbody>
<tr>
<td style="text-align: left;">
<p>event_id</p></td>
<td style="text-align: left;">number</td>
<td style="text-align: left;">162</td>
<td style="text-align: left;"><br /></td></tr>
<tr>
<td style="text-align: left;">
<p>event_type</p></td>
<td style="text-align: left;"><span style="color: rgb(23,43,77);text-decoration: none;"><span style="color: rgb(23,43,77);">string</span></span></td>
<td style="text-align: left;">FWRuleInfo</td>
<td style="text-align: left;"><br /></td></tr>
<tr>
<td style="text-align: left;">
<p>event_type_vendor</p></td>
<td style="text-align: left;"><span style="color: rgb(23,43,77);text-decoration: none;"><span style="color: rgb(23,43,77);">string</span></span></td>
<td style="text-align: left;">CommandOutput</td>
<td style="text-align: left;"><br /></td></tr>
<tr>
<td style="text-align: left;">
<p>event_*</p>
<p>rule_*</p></td>
<td style="text-align: left;"><a href="#EventFields">EventFields</a></td>
<td style="text-align: left;">Набор полей, описывающих служебные атрибуты события</td>
<td style="text-align: left;"><br /></td></tr>
<tr>
<td style="text-align: left;">dev_*</td>
<td style="text-align: left;"><a href="#DeviceFields">DeviceFields</a></td>
<td style="text-align: left;">Набор полей, описывающих хост, с которого было получено событие.</td>
<td style="text-align: left;"><br /></td></tr>
<tr>
<td style="text-align: left;">
<p>sensor_*</p>
<p>customer_*</p></td>
<td style="text-align: left;"><a href="#SensorFields">SensorFields</a></td>
<td style="text-align: left;">Набор полей, описывающих агент, выполнивший генерацию события, и использованную конфигурацию.</td>
<td style="text-align: left;"><br /></td></tr>
<tr>
<td style="text-align: left;">inventory_*</td>
<td style="text-align: left;"><a href="#InventoryFields">InventoryFields</a></td>
<td style="text-align: left;">
<p>Набор полей, описывающих параметры группы инвентаризации конфигурационного файла агента, на базе которой был выполнен сбор инвентаризационных данных.</p></td>
<td style="text-align: left;"><br /></td></tr>
<tr>
<td style="text-align: left;">proc_cmdline</td>
<td style="text-align: left;">string</td>
<td style="text-align: left;">Выполненная командная строка, инициировавшая генерацию события.</td>
<td style="text-align: left;">iptables -S</td></tr>
<tr>
<td style="text-align: left;">net_fw_rule</td>
<td style="text-align: left;">number</td>
<td style="text-align: left;">
<p>Отдельной правило из вывода &quot;iptables -S&quot;</p></td>
<td style="text-align: left;">
<p class="p1"><span class="s1">-A FORWARD -i docker0 -o docker0 -j ACCEPT</span></p></td></tr>
<tr>
<td>
<p>op_status</p></td>
<td><span style="color: rgb(23,43,77);">number</span></td>
<td>
<p>Код выхода командной строки.</p>
<p>(предупреждение) В случае, если выполнение команды было завершено по тайм-ауту (параметр конфигурации timeout), поле принимает значение -1, а к набору событий будет добавлено еще 1 событие, содержащее сообщение о принудительном завершении команды.</p></td>
<td>0</td></tr>
<tr>
<td>
<p>event_part</p></td>
<td><span style="color: rgb(23,43,77);">number</span></td>
<td>
<p>Номер очередной части вывода команды.</p>
<p>Нумерация начинается с 1 и заканчивается event_parts.</p></td>
<td>8</td></tr>
<tr>
<td>
<p>event_parts</p></td>
<td><span style="color: rgb(23,43,77);">number</span></td>
<td>
<p><span style="color: rgb(23,43,77);">Общее число частей в выводе команды.</span></p></td>
<td>15</td></tr></tbody></table>
<h1 class="auto-cursor-target">Инвентаризация общих каталогов (SMB, NFS)</h1>
<h2 class="auto-cursor-target">ShareInfo</h2>
<p>Данное событие генерируется на каждую директорию, к которым данный хост предоставляет доступ по сети через SMB или NFS.</p>
<h3>SMBSharedDirectoryFound</h3>
<p>Инвентаризация SMB-шар</p>
<table class="fixed-width wrapped" style="width: 76.2064%;"><colgroup><col style="width: 11.4805%;" /><col style="width: 12.2538%;" /><col style="width: 38.3675%;" /><col style="width: 37.7793%;" /></colgroup>
<tbody>
<tr>
<th style="text-align: center;">
<p>Поле</p></th>
<th style="text-align: center;">
<p>Тип</p></th>
<th style="text-align: center;">
<p>Описание</p></th>
<th style="text-align: center;">
<p>Пример значения</p></th></tr>
<tr>
<td>
<p>event_id</p></td>
<td>number</td>
<td>
<p>410</p></td>
<td><br /></td></tr>
<tr>
<td>
<p>event_type</p></td>
<td><span style="color: rgb(23,43,77);text-decoration: none;"><span style="color: rgb(23,43,77);">string</span></span></td>
<td>ShareInfo</td>
<td><br /></td></tr>
<tr>
<td>
<p>event_type_vendor</p></td>
<td><span style="color: rgb(23,43,77);text-decoration: none;"><span style="color: rgb(23,43,77);">string</span></span></td>
<td>
<p>SMBSharedDirectoryFound</p></td>
<td><br /></td></tr>
<tr>
<td>
<p>event_*</p>
<p>rule_*</p></td>
<td><a href="#EventFields" rel="nofollow">EventFields</a></td>
<td>Набор полей, описывающих служебные атрибуты события</td>
<td><br /></td></tr>
<tr>
<td>dev_*</td>
<td><a href="#DeviceFields" rel="nofollow">DeviceFields</a></td>
<td>Набор полей, описывающих хост, с которого было получено событие.</td>
<td><br /></td></tr>
<tr>
<td>
<p>sensor_*</p>
<p>customer_*</p></td>
<td><a href="#SensorFields" rel="nofollow">SensorFields</a></td>
<td>Набор полей, описывающих агент, выполнивший генерацию события, и использованную конфигурацию.</td>
<td><br /></td></tr>
<tr>
<td>inventory_*</td>
<td><a href="#InventoryFields" rel="nofollow">InventoryFields</a></td>
<td>
<p>Набор полей, описывающих параметры группы инвентаризации конфигурационного файла агента, на базе которой был выполнен сбор инвентаризационных данных.</p>
<p>Поле inventory_op_type должно принимать значение Added в следующих случаях:</p>
<ul>
<li>обнаружение в конфигурации новой сетевой директории;</li></ul>
<p>Поле InventoryState должно принимать значение Deleted в следующих случаях:</p>
<ul>
<li>удаление сетевой директории из конфигурационного файла;</li></ul>
<p>Поле InventoryState должно принимать значение Modified в следующих случаях:</p>
<ul>
<li>изменение параметров директории,</li>
<li>изменение содержимого директории,</li>
<li>изменение опций сетевой директории;</li></ul></td>
<td><br /></td></tr>
<tr>
<td>share_attrib</td>
<td>string</td>
<td>
<p>Список SMB опций, заданных для данной сетевой директории, в формате name1=value1|name2=value2...</p></td>
<td>
<p><span style="color: rgb(23,43,77);">valid users=tfox carole|public=no|writable=yes</span></p></td></tr>
<tr>
<td>file_dir</td>
<td>string</td>
<td>
<p>Абсолютный путь к сетевой директории в файловой системе хоста.</p></td>
<td>
<p>/srv/smbshare</p></td></tr>
<tr>
<td>file_dir_content</td>
<td>string</td>
<td>
<p>Список первых N имен объектов (в порядке обхода их операционной системой), находящихся в директории, разделенных символом |.</p>
<p>Количество объектов (N) доступно для конфигурации в параметрах события.</p></td>
<td>
<p>alice|bob|not_passwords.docx</p></td></tr>
<tr>
<td>file_dir_*</td>
<td>
<p><a href="#DirectoryFields" rel="nofollow">DirectoryFields</a></td>
<td>
<p>Набор атрибутов&nbsp; сетевой директории</p></td>
<td>
<p><br /></p></td></tr></tbody></table>
<h3>NFSSharedDirectoryFound</h3>
<p>Инвентаризация NFS-шар</p>
<table class="fixed-width wrapped" style="width: 76.4783%;"><colgroup><col style="width: 11.1433%;" /><col style="width: 12.3288%;" /><col style="width: 38.6459%;" /><col style="width: 37.7634%;" /></colgroup>
<tbody>
<tr>
<th style="text-align: center;">
<p>Поле</p></th>
<th style="text-align: center;">
<p>Тип</p></th>
<th style="text-align: center;">
<p>Описание</p></th>
<th style="text-align: center;">
<p>Пример значения</p></th></tr>
<tr>
<td>
<p>event_id</p></td>
<td>number</td>
<td>
<p>411</p></td>
<td><br /></td></tr>
<tr>
<td>
<p>event_type</p></td>
<td><span style="color: rgb(23,43,77);text-decoration: none;"><span style="color: rgb(23,43,77);">string</span></span></td>
<td>ShareInfo</td>
<td><br /></td></tr>
<tr>
<td>
<p>event_type_vendor</p></td>
<td><span style="color: rgb(23,43,77);text-decoration: none;"><span style="color: rgb(23,43,77);">string</span></span></td>
<td>
<p>NFSSharedDirectoryFound</p></td>
<td><br /></td></tr>
<tr>
<td>
<p>event_*</p>
<p>rule_*</p></td>
<td><a href="#EventFields" rel="nofollow">EventFields</a></td>
<td>Набор полей, описывающих служебные атрибуты события</td>
<td><br /></td></tr>
<tr>
<td>dev_*</td>
<td><a href="#DeviceFields" rel="nofollow">DeviceFields</a></td>
<td>Набор полей, описывающих хост, с которого было получено событие.</td>
<td><br /></td></tr>
<tr>
<td>
<p>sensor_*</p>
<p>customer_*</p></td>
<td><a href="#SensorFields" rel="nofollow">SensorFields</a></td>
<td>Набор полей, описывающих агент, выполнивший генерацию события, и использованную конфигурацию.</td>
<td><br /></td></tr>
<tr>
<td>inventory_*</td>
<td><a href="#InventoryFields" rel="nofollow">InventoryFields</a></td>
<td>
<p>Набор полей, описывающих параметры группы инвентаризации конфигурационного файла агента, на базе которой был выполнен сбор инвентаризационных данных.</p>
<p>Поле inventory_op_type должно принимать значение Added в следующих случаях:</p>
<ul>
<li>обнаружение в конфигурации новой сетевой директории;</li></ul>
<p>Поле InventoryState должно принимать значение Deleted в следующих случаях:</p>
<ul>
<li>удаление сетевой директории из конфигурационного файла;</li></ul>
<p>Поле InventoryState должно принимать значение Modified в следующих случаях:</p>
<ul>
<li>изменение параметров директории,</li>
<li>изменение содержимого директории,</li>
<li>изменение опций сетевой директории;</li></ul></td>
<td><br /></td></tr>
<tr>
<td>share_attrib</td>
<td>string</td>
<td>
<p>Список NFS опций, заданных для данной сетевой директории, в формате &lt;host1&gt;(&lt;options&gt;)|&lt;hostN&gt;(&lt;options&gt;)...</p></td>
<td>
<p><span style="color: rgb(23,43,77);">master(rw)|trusty(rw,no_root_squash)|*()</span></p></td></tr>
<tr>
<td>file_dir</td>
<td>string</td>
<td>
<p>Абсолютный путь к сетевой директории в файловой системе хоста.</p></td>
<td>
<p>/srv/smbshare</p></td></tr>
<tr>
<td>file_dir_content</td>
<td>string</td>
<td>
<p>Список первых N имен объектов (в порядке обхода их операционной системой), находящихся в директории, разделенных символом |.</p>
<p>Количество объектов (N) доступно для конфигурации в параметрах события.</p></td>
<td>
<p>alice|bob|not_passwords.docx</p></td></tr>
<tr>
<td>file_dir_*</td>
<td>
<p><a href="#DirectoryFields" rel="nofollow">DirectoryFields</a></td>
<td>
<p>Набор атрибутов сетевой директории</p></td>
<td>
<p><br /></p></td></tr></tbody></table>
<h1 class="auto-cursor-target">Инвентаризация смонтированных носителей</h1>
<h2 class="auto-cursor-target">MountInfo&nbsp;</h2>
<p>Данное событие генерируется при инвентаризации примонтированных носителей</p>
<table class="fixed-width wrapped" style="width: 76.2742%;"><colgroup><col style="width: 15.8314%;" /><col style="width: 12.3309%;" /><col style="width: 34.1289%;" /><col style="width: 37.7088%;" /></colgroup>
<tbody>
<tr>
<th style="text-align: center;">
<p>Поле</p></th>
<th style="text-align: center;">
<p>Тип</p></th>
<th style="text-align: center;">
<p>Описание</p></th>
<th style="text-align: center;">
<p>Пример значения</p></th></tr>
<tr>
<td>
<p>event_id</p></td>
<td>number</td>
<td>
<p>412</p></td>
<td><br /></td></tr>
<tr>
<td>
<p>event_type</p></td>
<td><span style="color: rgb(23,43,77);text-decoration: none;"><span style="color: rgb(23,43,77);">string</span></span></td>
<td>MountInfo</td>
<td><br /></td></tr>
<tr>
<td>
<p>event_type_vendor</p></td>
<td><span style="color: rgb(23,43,77);text-decoration: none;"><span style="color: rgb(23,43,77);">string</span></span></td>
<td>
<p>MountedFsFound</p></td>
<td><br /></td></tr>
<tr>
<td>
<p>event_*</p>
<p>rule_*</p></td>
<td><a href="#EventFields" rel="nofollow">EventFields</a></td>
<td>Набор полей, описывающих служебные атрибуты события</td>
<td><br /></td></tr>
<tr>
<td>dev_*</td>
<td><a href="#DeviceFields" rel="nofollow">DeviceFields</a></td>
<td>Набор полей, описывающих хост, с которого было получено событие.</td>
<td><br /></td></tr>
<tr>
<td>
<p>sensor_*</p>
<p>customer_*</p></td>
<td><a href="#SensorFields" rel="nofollow">SensorFields</a></td>
<td>Набор полей, описывающих агент, выполнивший генерацию события, и использованную конфигурацию.</td>
<td><br /></td></tr>
<tr>
<td>inventory_*</td>
<td><a href="#InventoryFields" rel="nofollow">InventoryFields</a></td>
<td>
<p>Набор полей, описывающих параметры группы инвентаризации конфигурационного файла агента, на базе которой был выполнен сбор инвентаризационных данных.</p>
<p>Поле inventory_op_type должно принимать значение Added при обнаружении смонтированной файловой системы, идентифицируемой полями dev_file_path, file_path, dev_fs_type.</p>
<p>Поле InventoryState должно принимать значение Deleted при размонтировании обнаруженной ранее файловой системы.</p>
<p>Поле InventoryState должно принимать значение Modified в случае изменения любого значения полей dev_mount_options, file_ace_mask, file_owner_id, file_group_id ранее обнаруженной файловой системы.</p></td>
<td><br /></td></tr>
<tr>
<td>file_*</td>
<td><a href="#FileFields" rel="nofollow">FileFields</a></td>
<td>Набор атрибутов точки монтирования</td>
<td><br /></td></tr>
<tr>
<td>file_path</td>
<td>string</td>
<td>Точка монтирования в дереве директорий.</td>
<td>/mnt/folder</td></tr>
<tr>
<td>dev_file_path</td>
<td>string</td>
<td>Имя смонтированного устройства.</td>
<td>/dev/sda1</td></tr>
<tr>
<td>dev_mount_options</td>
<td>string</td>
<td>Список опций монтирования, разделённых &quot;|&quot;.</td>
<td>rw|seclabel|nosuid|nodev|noexec|relatime|hugetlb</td></tr>
<tr>
<td>dev_fs_type</td>
<td>string</td>
<td>
<p>Тип смонтированной файловой системы.</p>
<p>Получаем списком разделённых &quot;|&quot; строк при обнаружении нескольких ФС.</p></td>
<td>tmpfs</td></tr></tbody></table>
<h1>Инвентаризация пользователей и групп</h1>
<h2>UserInfo</h2>
<p>Данное событие содержит информацию об учётной записи пользователя, обнаруженной в ходе сбора данных. Информация о пользователях извлекается из файлов passwd/shadow.</p>
<table class="fixed-width wrapped" style="width: 76.5777%;"><colgroup><col style="width: 15.5309%;" /><col style="width: 11.4104%;" /><col style="width: 34.3899%;" /><col style="width: 38.5896%;" /></colgroup>
<tbody>
<tr>
<th style="text-align: center;">
<p>Поле</p></th>
<th style="text-align: center;">
<p>Тип</p></th>
<th style="text-align: center;">
<p>Описание</p></th>
<th style="text-align: center;">
<p>Пример значения</p></th></tr>
<tr>
<td>
<p>event_id</p></td>
<td>number</td>
<td>
<p>184</p></td>
<td><br /></td></tr>
<tr>
<td>
<p>event_type</p></td>
<td><span style="color: rgb(23,43,77);text-decoration: none;"><span style="color: rgb(23,43,77);">string</span></span></td>
<td>UserInfo</td>
<td><br /></td></tr>
<tr>
<td>
<p>event_type_vendor</p></td>
<td><span style="color: rgb(23,43,77);text-decoration: none;"><span style="color: rgb(23,43,77);">string</span></span></td>
<td>
<p>UserFound</p></td>
<td><br /></td></tr>
<tr>
<td>
<p>event_*</p>
<p>rule_*</p></td>
<td><a href="#EventFields" rel="nofollow">EventFields</a></td>
<td>Набор полей, описывающих служебные атрибуты события</td>
<td><br /></td></tr>
<tr>
<td>dev_*</td>
<td><a href="#DeviceFields" rel="nofollow">DeviceFields</a></td>
<td>Набор полей, описывающих хост, с которого было получено событие.</td>
<td><br /></td></tr>
<tr>
<td>
<p>sensor_*</p>
<p>customer_*</p></td>
<td><a href="#SensorFields" rel="nofollow">SensorFields</a></td>
<td>Набор полей, описывающих агент, выполнивший генерацию события, и использованную конфигурацию.</td>
<td><br /></td></tr>
<tr>
<td>inventory_*</td>
<td><a href="#InventoryFields" rel="nofollow">InventoryFields</a></td>
<td>
<p>Набор полей, описывающих параметры группы инвентаризации конфигурационного файла агента, на базе которой был выполнен сбор инвентаризационных данных.</p>
<p>Поле<span>&nbsp;</span><code>inventory_op_type</code><span> принимает</span>&nbsp;значение<span>&nbsp;</span><code>Added</code><span>&nbsp;</span>в следующих случаях:</p>
<ul>
<li>создание нового пользователя в ОС (с учетом комбинации<span> usr_tgt_id</span><span>&nbsp;</span>+<span> usr_tgt_name</span>);</li></ul>
<p>Поле<span> <code>inventory_op_type</code> принимает</span>&nbsp;значение<span>&nbsp;</span><code>Deleted</code><span>&nbsp;</span>в следующих случаях:</p>
<ul>
<li>удаление пользователя;</li></ul>
<p>Поле<span> <code>inventory_op_type</code> принимает</span>&nbsp;значение<span>&nbsp;</span><code>Modified</code><span>&nbsp;</span>в следующих случаях:</p>
<ul>
<li>изменение значения одного из основных атрибутов пользователя:
<ul>
<li>домашний каталог,</li>
<li>командная оболочка по умолчанию,</li>
<li>комментарий к учётной записи (GECOS),</li>
<li>срок действия аккаунта;</li></ul></li>
<li>изменение атрибутов, указывающих на членство в группах:
<ul style="text-decoration: none;">
<li>имя основной группы,</li>
<li>id основной группы,</li>
<li>набор групп, участником которых является данный пользователь;</li></ul></li>
<li>изменение пароля и/или атрибутов парольной политики:
<ul>
<li>алгоритм хеша пароля пользователя,</li>
<li>признак запрета использования пароля,</li>
<li>признак возможной аутентификации без ввода пароля,</li>
<li>минимальный срок действия пароля,</li>
<li>максимальный срок действия пароля,</li>
<li>период уведомления об истечении срока действия пароля,</li>
<li>кол-во дней неактивности до блокировки учётной записи после истечения срока действия пароля.</li></ul></li></ul></td>
<td><br /></td></tr>
<tr>
<td>usr_tgt_name</td>
<td>string</td>
<td>Имя пользователя</td>
<td>testuser</td></tr>
<tr>
<td>usr_tgt_id</td>
<td><span style="color: rgb(23,43,77);">number</span></td>
<td>Идентификатор пользователя</td>
<td>1016</td></tr>
<tr>
<td>usr_tgt_group_id</td>
<td><span style="color: rgb(23,43,77);">number</span></td>
<td><span style="color: rgb(23,43,77);">ID основной группы пользователя</span></td>
<td>1017</td></tr>
<tr>
<td>usr_tgt_group_name</td>
<td><span style="color: rgb(23,43,77);">string</span></td>
<td><span style="color: rgb(23,43,77);">Имя основной группы пользователя</span></td>
<td>testuser</td></tr>
<tr>
<td>usr_tgt_*</td>
<td><span style="color: rgb(23,43,77);"><a href="#UserFields" rel="nofollow">UserFields</a></span></td>
<td>
<p style="text-align: left;">Набор полей, описывающих атрибуты пользователя</p></td>
<td><br /></td></tr>
<tr>
<td><span style="color: rgb(52,55,65);">usr_tgt_last_logon</span></td>
<td><span style="color: rgb(23,43,77);">string</span></td>
<td><span style="color: rgb(23,43,77);">Время последнего успешного входа пользователя в систему в формате ISO8601 UTC.</span></td>
<td><span style="color: rgb(23,43,77);">2022-01-14T07:00:15.935</span></td></tr>
<tr>
<td><span style="color: rgb(52,55,65);">usr_tgt_last_logon_elapsed</span></td>
<td><span style="color: rgb(23,43,77);text-decoration: none;"><span style="color: rgb(23,43,77);">number</span></span></td>
<td><span style="color: rgb(23,43,77);text-decoration: none;">Количество секунд, прошедших со времени последнего успешного входа пользователя в систему<span>&nbsp;(<span style="color: rgb(52,55,65);">usr_tgt_last_logon)</span></span></span><span style="color: rgb(23,43,77);text-decoration: none;"><span>&nbsp;</span>до момента формирования события.</span></td>
<td><span style="color: rgb(0,0,0);">81122456</span></td></tr>
<tr>
<td><span style="color: rgb(52,55,65);">net_src_ipv4</span></td>
<td><span style="color: rgb(23,43,77);">string</span></td>
<td><span style="color: rgb(23,43,77);">IPv4 адрес, с которого был произведен последний успешный вход пользователя в систему.</span></td>
<td><span style="color: rgb(0,0,0);">10.10.10.137</span></td></tr>
<tr>
<td><span style="color: rgb(52,55,65);">net_src_ipv6</span></td>
<td><span style="color: rgb(23,43,77);">string</span></td>
<td><span style="color: rgb(23,43,77);">IPv6 адрес, с которого был произведен последний успешный вход пользователя в систему.</span></td>
<td><span style="color: rgb(0,0,0);">fe80::6860:da10:6db5:c80a</span></td></tr>
<tr>
<td>auth_wtmp_*</td>
<td style="text-align: left;">
<p><a href="#LogonHistoryFields" rel="nofollow">LogonHistoryFields</a></p></td>
<td style="text-align: left;">
<p>Набор полей, описывающих исторические данные по количеству предшествовавших успешных логонов.&nbsp;</p></td>
<td><br /></td></tr></tbody></table>
<h2>GroupInfo</h2>
<p>Данное событие генерируется на каждую группу, обнаруженную в файле /etc/group, формируется на базе события FileLineInfo.</p>
<table class="fixed-width wrapped" style="width: 72.9766%;"><colgroup><col style="width: 14.6642%;" /><col style="width: 12.2612%;" /><col style="width: 33.8879%;" /><col style="width: 39.1867%;" /></colgroup>
<tbody>
<tr>
<th style="text-align: center;">
<p>Поле</p></th>
<th style="text-align: center;">
<p>Тип</p></th>
<th style="text-align: center;">
<p>Описание</p></th>
<th style="text-align: center;">
<p>Пример значения</p></th></tr>
<tr>
<td>
<p>event_id</p></td>
<td>number</td>
<td>
<p>404</p></td>
<td><br /></td></tr>
<tr>
<td>
<p>event_type</p></td>
<td><span style="color: rgb(23,43,77);text-decoration: none;"><span style="color: rgb(23,43,77);">string</span></span></td>
<td>GroupInfo</td>
<td><br /></td></tr>
<tr>
<td>
<p>event_type_vendor</p></td>
<td><span style="color: rgb(23,43,77);text-decoration: none;"><span style="color: rgb(23,43,77);">string</span></span></td>
<td>
<p>LineInFileFound</p></td>
<td><br /></td></tr>
<tr>
<td>
<p>event_*</p>
<p>rule_*</p></td>
<td><a href="#EventFields" rel="nofollow">EventFields</a></td>
<td>Набор полей, описывающих служебные атрибуты события</td>
<td><br /></td></tr>
<tr>
<td>dev_*</td>
<td><a href="#DeviceFields" rel="nofollow">DeviceFields</a></td>
<td>Набор полей, описывающих хост, с которого было получено событие.</td>
<td><br /></td></tr>
<tr>
<td>
<p>sensor_*</p>
<p>customer_*</p></td>
<td><a href="#SensorFields" rel="nofollow">SensorFields</a></td>
<td>Набор полей, описывающих агент, выполнивший генерацию события, и использованную конфигурацию.</td>
<td><br /></td></tr>
<tr>
<td>inventory_*</td>
<td><a href="#InventoryFields" rel="nofollow">InventoryFields</a></td>
<td>
<p>Набор полей, описывающих параметры группы инвентаризации конфигурационного файла агента, на базе которой был выполнен сбор инвентаризационных данных.</p></td>
<td><br /></td></tr>
<tr>
<td>group_name</td>
<td>string</td>
<td>Имя группы</td>
<td>www</td></tr>
<tr>
<td>group_id</td>
<td><span style="color: rgb(23,43,77);">number</span></td>
<td>Идентификатор группы</td>
<td>33</td></tr>
<tr>
<td>group_pwd_exists</td>
<td>bool</td>
<td>Установлен ли для группы пароль (<a href="https://linux.die.net/man/5/group">https://linux.die.net/man/5/group</a>) - true/false</td>
<td>false</td></tr></tbody></table>
<h2 class="auto-cursor-target">SSHKeyInfo</h2>
<p>Данное событие содержит информацию о публичном SSH-ключе, обнаруженном в ходе сбора данных. Информация о SSH-ключах извлекается из файлов authorized_keys в профилях пользователей, а также по иным путям, сконфигурированным в настройках сервиса SSHD.</p>
<p>Все возможные пути к файлам с авторизованными ключами излекаются следующим образом:</p>
<ul>
<li>$HOME/.ssh/authorized_keys и $HOME/.ssh/authorized_keys2 для каждого пользователя в системе вне зависимости от конфигурации SSH сервера.</li>
<li>Все другие пути из опции AuthorizedKeysFile конфигурационного файла sshd.</li></ul>
<table class="fixed-width wrapped" style="width: 1190.0px;"><colgroup><col style="width: 175.0px;" /><col style="width: 142.0px;" /><col style="width: 464.0px;" /><col style="width: 408.0px;" /></colgroup>
<tbody>
<tr>
<th style="text-align: center;">
<p>Поле</p></th>
<th style="text-align: center;">
<p>Тип</p></th>
<th style="text-align: center;">
<p>Описание</p></th>
<th style="text-align: center;">
<p>Пример значения</p></th></tr>
<tr>
<td>
<p>event_id</p></td>
<td>number</td>
<td>
<p>185</p></td>
<td><br /></td></tr>
<tr>
<td>
<p>event_type</p></td>
<td><span style="color: rgb(23,43,77);text-decoration: none;"><span style="color: rgb(23,43,77);">string</span></span></td>
<td>SSHKeyInfo</td>
<td><br /></td></tr>
<tr>
<td>
<p>event_type_vendor</p></td>
<td><span style="color: rgb(23,43,77);text-decoration: none;"><span style="color: rgb(23,43,77);">string</span></span></td>
<td>
<p>SSHAuthorizedKeyFound</p></td>
<td><br /></td></tr>
<tr>
<td>
<p>event_*</p>
<p>rule_*</p></td>
<td><a href="#EventFields" rel="nofollow">EventFields</a></td>
<td>Набор полей, описывающих служебные атрибуты события</td>
<td><br /></td></tr>
<tr>
<td>dev_*</td>
<td><a href="#DeviceFields" rel="nofollow">DeviceFields</a></td>
<td>Набор полей, описывающих хост, с которого было получено событие.</td>
<td><br /></td></tr>
<tr>
<td>
<p>sensor_*</p>
<p>customer_*</p></td>
<td><a href="#SensorFields" rel="nofollow">SensorFields</a></td>
<td>Набор полей, описывающих агент, выполнивший генерацию события, и использованную конфигурацию.</td>
<td><br /></td></tr>
<tr>
<td>inventory_*</td>
<td><a href="#InventoryFields" rel="nofollow">InventoryFields</a></td>
<td>
<p>Набор полей, описывающих параметры группы инвентаризации конфигурационного файла агента, на базе которой был выполнен сбор инвентаризационных данных.</p>
<p>Поле inventory_op_type должно принимать значение Added в следующих случаях:</p>
<ul>
<li>обнаружение нового авторизованного SSH ключа (как уже в известном, так и в новом обнаруженном файле).</li></ul>
<p>Поле InventoryState должно принимать значение Deleted в следующих случаях:</p>
<ul>
<li>удаление авторизованного SSH ключа из файла.</li></ul>
<p>Поле InventoryState должно принимать значение Modified в следующих случаях:</p>
<ul>
<li>изменение опций ключа;</li>
<li>включение/исключение ключа из конфигурации;</li>
<li>изменение владельца или прав доступа к файлу, содержащему данный ключ.</li></ul></td>
<td><br /></td></tr>
<tr>
<td>usr_tgt_name</td>
<td><span style="color: rgb(23,43,77);">string</span></td>
<td><span style="color: rgb(23,43,77);">Имя пользователя, к которому относится данный SSH ключ</span></td>
<td>testuser</td></tr>
<tr>
<td>usr_tgt_id</td>
<td>
<p style="text-align: left;"><span style="color: rgb(23,43,77);text-decoration: none;"><span style="color: rgb(23,43,77);">number</span></span></p></td>
<td>
<p style="text-align: left;"><span style="color: rgb(23,43,77);text-decoration: none;">ID пользователя, к которому относится данный SSH ключ.</span></p>
<p style="text-align: left;">Чтобы определить наличие реальной возможности использования данного ключа для аутентификации пользователя, необходимо учитывать значения полей <code>UserSSHAuthKeysFileIsConfigured</code>,<span>&nbsp;</span><code>UserSSHAuthKeysFileUserID</code>,<span>&nbsp;</span><code>UserSSHAuthKeysFileMode</code>.</p></td>
<td>1016</td></tr>
<tr>
<td>auth_key_algo</td>
<td><span style="color: rgb(23,43,77);">string</span></td>
<td><span style="color: rgb(23,43,77);">Алгоритм (тип) SSH ключа.</span></td>
<td>ssh-rsa</td></tr>
<tr>
<td>auth_key_description</td>
<td><span style="color: rgb(23,43,77);">string</span></td>
<td><span style="color: rgb(23,43,77);">Комментарий, заданный для ключа в данном<span>&nbsp;</span></span><code style="text-align: left;">authorized_keys</code><span style="color: rgb(23,43,77);"><span>&nbsp;</span>файле</span></td>
<td>testuser@site.com</td></tr>
<tr>
<td>auth_key_fingerprint</td>
<td>
<p style="text-align: left;"><span style="color: rgb(23,43,77);text-decoration: none;"><span style="color: rgb(23,43,77);">string</span></span></p></td>
<td>
<p style="text-align: left;"><span style="color: rgb(23,43,77);text-decoration: none;">Отпечаток (ID) ключа в формате аналогичном<span>&nbsp;</span><code>auth.log</code>&nbsp;:<span>&nbsp;</span><code>&quot;SHA256:&quot;base64(sha256(key.pub))</code>.</span></p>
<p style="text-align: left;">Ref:</p>
<ul style="text-align: left;">
<li><code>ssh-keygen -lf /path/to/key.pub</code>,</li>
<li><a href="https://superuser.com/questions/421997/what-is-a-ssh-key-fingerprint-and-how-is-it-generated" class="external-link">https://superuser.com/questions/421997/what-is-a-ssh-key-fingerprint-and-how-is-it-generated</a>,</li>
<li><a href="https://www.openssh.com/txt/release-6.8" class="external-link" style="text-decoration: none;">https://www.openssh.com/txt/release-6.8</a>,</li>
<li><a class="external-link" style="text-decoration: none;" href="https://tools.ietf.org/html/rfc4648#section-3.2">https://tools.ietf.org/html/rfc4648#section-3.2</a><span>&nbsp;</span>(unpadded base64 encoding).&nbsp;</li></ul></td>
<td>SHA256:jM7/lx3eNaX6ktCCbnZWvkcnrhW6zqK3gCGnFGAOb7M</td></tr>
<tr>
<td>auth_key_length</td>
<td><span style="color: rgb(23,43,77);">number</span></td>
<td><span style="color: rgb(23,43,77);">Длина криптографического ключа в битах.</span></td>
<td>3072</td></tr>
<tr>
<td>auth_key_options</td>
<td><span style="color: rgb(23,43,77);">string</span></td>
<td><span style="color: rgb(23,43,77);">Набор опций, определенных для ключа в данном<span>&nbsp;</span><code style="text-align: left;">authorized_keys</code><span>&nbsp;</span>файле, перечисленных через символ<span>&nbsp;</span><code style="text-align: left;">|</code>.</span></td>
<td><span style="color: rgb(23,43,77);">no-port-forwarding|no-X11-forwarding</span></td></tr>
<tr>
<td>auth_key_pub</td>
<td><span style="color: rgb(23,43,77);">string</span></td>
<td><span style="color: rgb(23,43,77);">Значение публичного ключа в формате<span>&nbsp;</span></span><code style="text-align: left;">base64</code><span style="color: rgb(23,43,77);">.</span></td>
<td style="text-align: inherit;">c3NoLXJzYSBBQUFBQjNO...</td></tr>
<tr>
<td>file_path</td>
<td><span style="color: rgb(23,43,77);">string</span></td>
<td><span style="color: rgb(23,43,77);">Путь к файлу, в котором обнаружен SSH-ключ</span></td>
<td style="text-align: inherit;">/home/testuser/.ssh/authorized_keys</td></tr>
<tr>
<td>file_path_isconf</td>
<td>
<p style="text-align: left;">bool</p></td>
<td>
<p style="text-align: left;">Признак того, что файл<span> file_path</span><span>&nbsp;</span>сконфигурирован как<span>&nbsp;</span><span style="color: rgb(23,43,77);text-decoration: none;"><code>authorized_keys</code></span><span>&nbsp;</span>файл для пользователя&nbsp;<span style="color: rgb(23,43,77);text-decoration: none;">Username.</span></p>
<p style="text-align: left;">Это не является достаточным условием того, что ключ может быть использован для авторизации. Помимо этого<span>&nbsp;</span><span style="color: rgb(23,43,77);text-decoration: none;"><code>authorized_keys</code></span><span>&nbsp;</span>файл должен принадлежать пользователю<span>&nbsp;</span><code><span style="color: rgb(23,43,77);text-decoration: none;">Username</span></code><span style="color: rgb(23,43,77);text-decoration: none;">&nbsp;и иметь права доступа<span>&nbsp;</span><code>0400</code>.</span></p></td>
<td style="text-align: inherit;">true</td></tr>
<tr>
<td>file_line</td>
<td><span style="color: rgb(23,43,77);">number</span></td>
<td><span style="color: rgb(23,43,77);">Порядковый номер текущего ключа в файле<span> file_path</span></span><span style="color: rgb(23,43,77);">.</span></td>
<td style="text-align: inherit;">2</td></tr>
<tr>
<td>file_lines</td>
<td><span style="color: rgb(23,43,77);">number</span></td>
<td><span style="color: rgb(23,43,77);">Количество записей с авторизованными ключами в файле<span> file_path</span></span><span style="color: rgb(23,43,77);">.</span></td>
<td style="text-align: inherit;">8</td></tr>
<tr>
<td>file_*</td>
<td><span style="color: rgb(23,43,77);"><a href="#FileFields" rel="nofollow">FileFields</a></span></td>
<td><span style="color: rgb(23,43,77);">Набор полей, описывающих параметры файла, в котором обнаружен SSH-ключ</span></td>
<td style="text-align: inherit;"><br /></td></tr></tbody></table>
<h2>LogonOutgoingHistory</h2>
<p>Инвентаризация истории исходящих SSH-подключений, основана на инвентаризации содержимого файлов known_hosts.</p>
<table class="fixed-width wrapped" style="width: 75.1214%;"><colgroup><col style="width: 14.2973%;" /><col style="width: 9.61228%;" /><col style="width: 27.4637%;" /><col style="width: 48.6268%;" /></colgroup>
<tbody>
<tr>
<th style="text-align: center;">
<p>Поле</p></th>
<th style="text-align: center;">
<p>Тип</p></th>
<th style="text-align: center;">
<p>Описание</p></th>
<th style="text-align: center;">
<p>Пример значения</p></th></tr>
<tr>
<td style="text-align: left;">
<p>nt_id</p></td>
<td style="text-align: left;">number</td>
<td style="text-align: left;">404</td>
<td style="text-align: left;"><br /></td></tr>
<tr>
<td style="text-align: left;">
<p>event_type</p></td>
<td style="text-align: left;"><span style="color: rgb(23,43,77);text-decoration: none;"><span style="color: rgb(23,43,77);">string</span></span></td>
<td style="text-align: left;">LogonOutgoingHistory</td>
<td style="text-align: left;"><br /></td></tr>
<tr>
<td style="text-align: left;">
<p>event_type_vendor</p></td>
<td style="text-align: left;"><span style="color: rgb(23,43,77);text-decoration: none;"><span style="color: rgb(23,43,77);">string</span></span></td>
<td style="text-align: left;">LineInFileFound</td>
<td style="text-align: left;"><br /></td></tr>
<tr>
<td style="text-align: left;">
<p>event_*</p>
<p>rule_*</p></td>
<td style="text-align: left;"><a href="#EventFields">EventFields</a></td>
<td style="text-align: left;">Набор полей, описывающих служебные атрибуты события</td>
<td style="text-align: left;"><br /></td></tr>
<tr>
<td style="text-align: left;">dev_*</td>
<td style="text-align: left;"><a href="#DeviceFields">DeviceFields</a></td>
<td style="text-align: left;">Набор полей, описывающих хост, с которого было получено событие.</td>
<td style="text-align: left;"><br /></td></tr>
<tr>
<td style="text-align: left;">
<p>sensor_*</p>
<p>customer_*</p></td>
<td style="text-align: left;"><a href="#SensorFields">SensorFields</a></td>
<td style="text-align: left;">Набор полей, описывающих агент, выполнивший генерацию события, и использованную конфигурацию.</td>
<td style="text-align: left;"><br /></td></tr>
<tr>
<td style="text-align: left;">inventory_*</td>
<td style="text-align: left;"><a href="#InventoryFields">InventoryFields</a></td>
<td style="text-align: left;">
<p>Набор полей, описывающих параметры группы инвентаризации конфигурационного файла агента, на базе которой был выполнен сбор инвентаризационных данных.</p></td>
<td style="text-align: left;"><br /></td></tr>
<tr>
<td style="text-align: left;">file_path</td>
<td style="text-align: left;">string</td>
<td style="text-align: left;">Абсолютный путь к файлу known_hosts, из которого извлечена текущая запись</td>
<td style="text-align: left;">/root/.ssh/known_hosts</td></tr>
<tr>
<td style="text-align: left;">file_line</td>
<td style="text-align: left;">number</td>
<td style="text-align: left;">
<p>Номер строки в файле.</p>
<p>Если в конфигурации применяется параметр last, то строки нумеруются с конца, начиная с -1, далее в порядке убывания арифметической прогрессии (пример: -1, -2, -3, -4, -5, ...).</p></td>
<td style="text-align: left;">5</td></tr>
<tr>
<td style="text-align: left;">file_lines</td>
<td style="text-align: left;">number</td>
<td style="text-align: left;">
<p>Общее количество строк в файле.</p>
<p>Если в конфигурации применяется параметр last, то LinesTotal не заполняется.</p></td>
<td style="text-align: left;">8</td></tr>
<tr>
<td style="text-align: left;">file_match_pattern</td>
<td style="text-align: left;">string</td>
<td style="text-align: left;">Поле с результатом матчинга регулярного выражения (аналогично выделению цветом grep).</td>
<td style="text-align: left;">
<p>.*</p></td></tr>
<tr>
<td style="text-align: left;">file_match</td>
<td style="text-align: left;">string</td>
<td style="text-align: left;">Содержимое строки, соответствующее одному из указанных регулярных выражений.</td>
<td style="text-align: left;">10.3.132.91 ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIF4zWMZ731CX9npVMRnXUDvwvAdFH8zHzor0tDMZJdns</td></tr>
<tr>
<td>net_dst_ipv4</td>
<td>string</td>
<td>IPv4-адрес SSH-сервера, извлечённый из&nbsp;known_hosts. Заполняется только в том случае, если в настройках ssh-клиента не включено хеширование адресов (HashKnownHosts No)</td>
<td>10.3.132.91</td></tr>
<tr>
<td>net_dst_ipv6</td>
<td style="text-align: left;">string</td>
<td style="text-align: left;">IPv6-адрес SSH-сервера, извлечённый из&nbsp;known_hosts. Заполняется только в том случае, если в настройках ssh-клиента не включено хеширование адресов (HashKnownHosts No)</td>
<td><span style="color: rgb(23,43,77);">fe80::6860:da10:6db5:c80a</span></td></tr>
<tr>
<td>net_dst_port</td>
<td style="text-align: left;">number</td>
<td style="text-align: left;">Номер порта SSH-сервера (если использовался нестандартные known_hosts). Заполняется только в том случае, если в настройках ssh-клиента не включено хеширование адресов (HashKnownHosts No)</td>
<td><span style="color: rgb(23,43,77);">2222</span></td></tr>
<tr>
<td>net_dst_hostname</td>
<td>string</td>
<td>Hostname SSH-сервера, извлечённый из known_hosts. Заполняется только в том случае, если в настройках ssh-клиента не включено хеширование адресов (HashKnownHosts No)</td>
<td><span style="color: rgb(23,43,77);">msk03-kubernetes-master-lab-03</span></td></tr>
<tr>
<td>net_dst_hostname_ipv4</td>
<td><br /></td>
<td>Hostname SSH-сервера, полученный путём обратного резолва net_dst_ipv4 или net_dst_ipv6 в имя. Заполняется только в том случае, если в настройках ssh-клиента не включено хеширование адресов (HashKnownHosts No) и удалось выполнить обратный резолв IP-адреса SSH-сервера</td>
<td><span style="color: rgb(23,43,77);"><a href="http://resolved.name.com">resolved.name.com</a></span></td></tr>
<tr>
<td>net_src_iface</td>
<td>string</td>
<td>Имя сетевого интерфейса, через который выполнялось подключение по SSH (если присутствовало в файле known_hosts)</td>
<td><span style="color: rgb(23,43,77);">ens33</span></td></tr>
<tr>
<td><span style="color: rgb(23,43,77);">auth_key_algo</span></td>
<td>string</td>
<td><span style="color: rgb(23,43,77);">Алгоритм (тип) SSH ключа.</span></td>
<td>ssh-ed25519</td></tr>
<tr>
<td><span style="color: rgb(23,43,77);">auth_key_pub</span></td>
<td>string</td>
<td>Публичный ключ SSH-сервера</td>
<td>AAAAC3NzaC1lZDI1NTE5AAAAIF4zWMZ731CX9npVMRnXUDvwvAdFH8zHzor0tDMZJdns</td></tr>
<tr>
<td><span style="color: rgb(23,43,77);">auth_key_description</span></td>
<td>string</td>
<td>Описание ключа</td>
<td><br /></td></tr></tbody></table>
<h2 class="auto-cursor-target">SudoersInfo</h2>
<p><ac:inline-comment-marker ac:ref="84a21a38-17ea-4184-b5bd-3a51f6e7ca4a">Данное событие содержит информацию об отдельно записи из файла sudoers</ac:inline-comment-marker><span style="letter-spacing: 0.0px;">.&nbsp;</span>Для каждой строки с правилом в файле sudoers генерируется отдельное &nbsp;событие. Если правило содержит определенный явным образом список исполняемых файлов, вместо одного события на правило целиком генерируется по событию на каждый извлеченный из правила исполняемый файл.</p>
<table class="fixed-width wrapped" style="width: 82.4029%;"><colgroup><col style="width: 13.1812%;" /><col style="width: 8.24742%;" /><col style="width: 48.4536%;" /><col style="width: 30.0442%;" /></colgroup>
<tbody>
<tr>
<th style="text-align: center;">
<p>Поле</p></th>
<th style="text-align: center;">
<p>Тип</p></th>
<th style="text-align: center;">
<p>Описание</p></th>
<th style="text-align: center;">
<p>Пример значения</p></th></tr>
<tr>
<td>
<p>event_id</p></td>
<td>number</td>
<td>
<p>401</p></td>
<td><br /></td></tr>
<tr>
<td>
<p>event_type</p></td>
<td><span style="color: rgb(23,43,77);text-decoration: none;"><span style="color: rgb(23,43,77);">string</span></span></td>
<td>SudoersInfo</td>
<td><br /></td></tr>
<tr>
<td>
<p>event_type_vendor</p></td>
<td><span style="color: rgb(23,43,77);text-decoration: none;"><span style="color: rgb(23,43,77);">string</span></span></td>
<td>
<p>SudoersEntryFound</p></td>
<td><br /></td></tr>
<tr>
<td>
<p>event_*</p>
<p>rule_*</p></td>
<td><a href="#EventFields" rel="nofollow">EventFields</a></td>
<td>Набор полей, описывающих служебные атрибуты события</td>
<td><br /></td></tr>
<tr>
<td>dev_*</td>
<td><a href="#DeviceFields" rel="nofollow">DeviceFields</a></td>
<td>Набор полей, описывающих хост, с которого было получено событие.</td>
<td><br /></td></tr>
<tr>
<td>
<p>sensor_*</p>
<p>customer_*</p></td>
<td><a href="#SensorFields" rel="nofollow">SensorFields</a></td>
<td>Набор полей, описывающих агент, выполнивший генерацию события, и использованную конфигурацию.</td>
<td><br /></td></tr>
<tr>
<td>inventory_*</td>
<td><a href="#InventoryFields" rel="nofollow">InventoryFields</a></td>
<td>
<p>Набор полей, описывающих параметры группы инвентаризации конфигурационного файла агента, на базе которой был выполнен сбор инвентаризационных данных.</p>
<p>Поле<span>&nbsp;</span><code>inventory_state_op</code><span>&nbsp;</span>принимает значение<span>&nbsp;</span><code>Added</code><span>&nbsp;</span>в следующих случаях:</p>
<ul>
<li style="list-style-type: none;">
<ul style="text-decoration: none;">
<li>добавление новой строки<span>&nbsp;</span><strong>с правилом</strong><span>&nbsp;</span>в файл sudoers;</li>
<li>изменение существующей строки с правилом, в т.ч. в результате изменения алиаса, входящего в правило.</li></ul></li></ul>
<p>Поле<span> <code>inventory_state_op принимает</code></span>&nbsp;значение<span>&nbsp;</span><code>Deleted</code><span>&nbsp;</span>в следующих случаях:</p>
<ul>
<li>удаление строки с правилом из файла sudoers.</li></ul></td>
<td><br /></td></tr>
<tr>
<td>sudoers_file_path</td>
<td><span style="color: rgb(23,43,77);">string</span></td>
<td>Путь к файлу sudoers, из которого извлечено правило.</td>
<td style="text-align: inherit;">/etc/passwd</td></tr>
<tr>
<td>sudoers_file_size</td>
<td><span style="color: rgb(23,43,77);">number</span></td>
<td>Размер <span style="color: rgb(23,43,77);">файла sudoers, из которого извлечено правило.</span></td>
<td>571</td></tr>
<tr>
<td>sudoers_file_type</td>
<td><span style="color: rgb(23,43,77);">string</span></td>
<td><span style="color: rgb(23,43,77);">Тип файлового объекта, путь к которому указан в sudoers_file_path.</span> Возможные значения:
<ul style="text-align: left;">
<li><code>File</code>,</li>
<li><code>Directory</code>,&nbsp;</li>
<li><code>Link</code>,</li>
<li><code>Socket</code>,&nbsp;</li>
<li><code>Pipe</code>,</li>
<li><code>Block Device</code>,</li>
<li><code>Character Device</code>.</li></ul></td>
<td>File</td></tr>
<tr>
<td>sudoers_file_owner_id</td>
<td><span style="color: rgb(23,43,77);">number</span></td>
<td>Идентификатор пользователя-владельца <span style="color: rgb(23,43,77);">файла sudoers</span></td>
<td>1009</td></tr>
<tr>
<td>sudoers_file_owner_name</td>
<td><span style="color: rgb(23,43,77);">string</span></td>
<td>Имя пользователя-владельца <span style="color: rgb(23,43,77);">файла sudoers,</span></td>
<td>testuser</td></tr>
<tr>
<td>sudoers_file_group_id</td>
<td><span style="color: rgb(23,43,77);">number</span></td>
<td>Идентификатор группы <span style="color: rgb(23,43,77);">файла sudoers</span></td>
<td>1010</td></tr>
<tr>
<td>sudoers_file_group_name</td>
<td><span style="color: rgb(23,43,77);">string</span></td>
<td>Имя группы <span style="color: rgb(23,43,77);">файла sudoers,</span></td>
<td>testuser</td></tr>
<tr>
<td>sudoers_file_ace_mask</td>
<td><span style="color: rgb(23,43,77);"><span style="color: rgb(23,43,77);text-decoration: none;">string</span></span></td>
<td><span style="color: rgb(23,43,77);">Маска атрибутов файла sudoers, в формате unix extended file mode (e.g. &quot;0100664&quot;).</span></td>
<td>0100600</td></tr>
<tr>
<td>sudoers_file_atime</td>
<td><span style="color: rgb(23,43,77);">string</span></td>
<td><span style="color: rgb(23,43,77);">Время последнего доступа к файлу sudoers в формате<span>&nbsp;</span></span><code style="text-align: left;">ISO8601</code><span style="color: rgb(23,43,77);">.</span></td>
<td>2023-10-02T22:03:39.987</td></tr>
<tr>
<td>sudoers_file_mtime</td>
<td><span style="color: rgb(23,43,77);">string</span></td>
<td><span style="color: rgb(23,43,77);">Время последнего изменения файла sudoers в формате<span>&nbsp;</span></span><code style="text-align: left;">ISO8601</code><span style="color: rgb(23,43,77);">.</span></td>
<td>2023-10-02T12:39:50.500</td></tr>
<tr>
<td>sudoers_file_crtime</td>
<td>
<p style="text-align: left;"><span style="color: rgb(23,43,77);">string</span></p></td>
<td>
<p style="text-align: left;"><span style="color: rgb(23,43,77);">Время создания файла sudoers в формате<span>&nbsp;</span></span><code style="text-align: left;">ISO8601</code><span style="color: rgb(23,43,77);">. </span>Досутпно с Linux<span>&nbsp;</span><span style="color: rgb(48,48,48);text-decoration: none;">4.11+ (<a class="external-link" href="https://man7.org/linux/man-pages/man2/statx.2.html#VERSIONS">ref</a>).</span></p></td>
<td>2023-10-02T12:39:50.500</td></tr>
<tr>
<td>sudoers_file_age</td>
<td><span style="color: rgb(23,43,77);">number</span></td>
<td>Возраст <span style="color: rgb(23,43,77);">файла sudoers</span><span style="color: rgb(23,43,77);"> - количество секунд с момента создания файла sudoers до формирования события</span></td>
<td>9100</td></tr>
<tr>
<td>sudoers_file_mage</td>
<td><span style="color: rgb(23,43,77);">number</span></td>
<td><span style="color: rgb(23,43,77);">Количество секунд с момента последнего изменения файла sudoers, до формирования события</span></td>
<td>1200</td></tr>
<tr>
<td>sudoers_file_inode</td>
<td><span style="color: rgb(23,43,77);">number</span></td>
<td><span style="color: rgb(23,43,77);">Номер<span>&nbsp;</span></span><code style="text-align: left;">inode <span style="color: rgb(23,43,77);">файла sudoers</span></code><span style="color: rgb(23,43,77);">, однозначно идентифицирующий данный объект файловой системы.</span></td>
<td>2129778</td></tr>
<tr>
<td>sudoers_file_inode_flags</td>
<td>
<p style="text-align: left;"><span style="color: rgb(23,43,77);">string</span></p></td>
<td>
<p style="text-align: left;"><code>Inode</code>-флаги, присвоенные <span style="color: rgb(23,43,77);">файлу sudoers</span>&nbsp;в формате аналогичном утилите<span>&nbsp;</span><code>lstattr</code>.</p>
<p style="text-align: left;">Подробнее см&nbsp;<code><a href="https://man7.org/linux/man-pages/man1/chattr.1.html#DESCRIPTION" class="external-link">$ man 7 chattr</a></code>.</p></td>
<td><span style="color: rgb(23,43,77);">-----------I--e-----</span></td></tr>
<tr>
<td>sudoers_file_nlink</td>
<td><span style="color: rgb(23,43,77);">number</span></td>
<td><span style="color: rgb(23,43,77);">Количество жестких ссылок (</span><em style="text-align: left;">hard links</em><span style="color: rgb(23,43,77);">) на файл sudoers (количество других объектов в системе с тем же значением<span>&nbsp;</span></span><code style="text-align: left;">inode</code><span style="color: rgb(23,43,77);">).</span></td>
<td>1</td></tr>
<tr>
<td>sudoers_file_tgt_path</td>
<td>
<p style="text-align: left;"><span style="color: rgb(23,43,77);">string</span></p></td>
<td>
<p style="text-align: left;">Путь, на который указывает символическая ссылка из <span style="color: rgb(23,43,77);">sudoers_file_path</span>. Заполняется только в случае, если файловый объект является символической ссылкой.</p></td>
<td>/etc/some/file</td></tr>
<tr>
<td>sudoers_file_tgt_ace_mask</td>
<td>
<p style="text-align: left;"><span style="color: rgb(23,43,77);text-decoration: none;"><span style="color: rgb(23,43,77);">string</span></span></p></td>
<td>
<p style="text-align: left;"><span style="color: rgb(23,43,77);text-decoration: none;">Маска атрибутов файлового объекта</span>, на который указывает символическая ссылка из <span style="color: rgb(23,43,77);">sudoers_file_path</span>,<span>&nbsp;</span><span style="color: rgb(23,43,77);text-decoration: none;">в формате unix extended file mode</span>.</p>
<p style="text-align: left;">Заполняется только в случае, если файловый объект является символической ссылкой.</p></td>
<td>0100600</td></tr>
<tr>
<td>sudoers_file_tgt_size</td>
<td><span style="color: rgb(23,43,77);">number</span></td>
<td><span style="color: rgb(23,43,77);">Размер файлового объекта в байта, на который указывает символическая ссылка из sudoers_file_path</span></td>
<td>571</td></tr>
<tr>
<td>sudoers_def</td>
<td><span style="color: rgb(23,43,77);text-decoration: none;"><span style="color: rgb(23,43,77);">string</span></span></td>
<td>
<p>Набор переопределенных в sudoers файле опций по-умолчанию (DEFAULTS).</p></td>
<td>env_reset|secure_path=\&quot;/usr/<a href="http://sbin/sbin\">sbin:/sbin\</a>&quot;</td></tr>
<tr>
<td>sudoers_rule</td>
<td><span style="color: rgb(23,43,77);text-decoration: none;"><span style="color: rgb(23,43,77);">string</span></span></td>
<td>
<p>Исходное sudoers правило (без разрешения псевдонимов).</p></td>
<td>root,uzer ALL = (ALL) sudoedit : ALL = (:operator) EDITOR, /bin/notexit_file_path</td></tr>
<tr>
<td>sudoers_users</td>
<td><span style="color: rgb(23,43,77);text-decoration: none;"><span style="color: rgb(23,43,77);">string</span></span></td>
<td>
<p>Список пользователей, для которых определено данное правило.</p></td>
<td>root,uzer&nbsp;</td></tr>
<tr>
<td>sudoers_hosts</td>
<td><span style="color: rgb(23,43,77);text-decoration: none;"><span style="color: rgb(23,43,77);">string</span></span></td>
<td>
<p>Список хостов, для которых определено данное правило.</p></td>
<td>ALL</td></tr>
<tr>
<td>sudoers_runas</td>
<td><span style="color: rgb(23,43,77);text-decoration: none;"><span style="color: rgb(23,43,77);">string</span></span></td>
<td>
<p>Список пользователей в формате user(,user)*:group(,group)*, от лица которых разрешена имперсонация при выполнении правила.</p></td>
<td>:operator</td></tr>
<tr>
<td>cmdline</td>
<td><span style="color: rgb(23,43,77);text-decoration: none;"><span style="color: rgb(23,43,77);">string</span></span></td>
<td>
<p>Команда, для которой определено данное правило.</p></td>
<td>/usr/bin/vi</td></tr>
<tr>
<td>file_path</td>
<td><span style="color: rgb(23,43,77);text-decoration: none;"><span style="color: rgb(23,43,77);">string</span></span></td>
<td>
<p>Извлеченный из SudoersCommand путь к исполняемому файлу.</p>
<p>Присутствует в событии только в случае, если в составе cmdline указан абсолютный путь к regular файлу.</p></td>
<td>/usr/bin/vi</td></tr>
<tr>
<td>file_exists</td>
<td>bool</td>
<td>
<p>Признак того, что file_path существует.</p>
<p>Присутствует в событии только в случае, если file_path != &quot;&quot;.</p></td>
<td>true</td></tr>
<tr>
<td>file_*</td>
<td><span style="color: rgb(23,43,77);"><a href="#FileFields" rel="nofollow">FileFields</a></span></td>
<td>
<p>Набор полей, описывающих файл file_path.</p>
<p>Присутствует в событии только в случае, если file_path != &quot;&quot;.</p></td>
<td><br /></td></tr></tbody></table>
<h1>Инвентаризация пользовательских сессий</h1>
<h2>LogonInfo</h2>
<p>Данное событие содержит информацию об активной пользовательской сессии, обнаруженной в ходе сбора данных.</p>
<table class="fixed-width wrapped" style="width: 83.9199%;"><colgroup><col style="width: 12.509%;" /><col style="width: 9.18294%;" /><col style="width: 47.7946%;" /><col style="width: 30.5134%;" /></colgroup>
<tbody>
<tr>
<th style="text-align: center;">
<p>Поле</p></th>
<th style="text-align: center;">
<p>Тип</p></th>
<th style="text-align: center;">
<p>Описание</p></th>
<th style="text-align: center;">
<p>Пример значения</p></th></tr>
<tr>
<td>
<p>event_id</p></td>
<td>number</td>
<td>
<p>183</p></td>
<td><br /></td></tr>
<tr>
<td>
<p>event_type</p></td>
<td><span style="color: rgb(23,43,77);text-decoration: none;"><span style="color: rgb(23,43,77);">string</span></span></td>
<td>LogonInfo</td>
<td><br /></td></tr>
<tr>
<td>
<p>event_type_vendor</p></td>
<td><span style="color: rgb(23,43,77);text-decoration: none;"><span style="color: rgb(23,43,77);">string</span></span></td>
<td>
<p>UserLogonFound</p></td>
<td><br /></td></tr>
<tr>
<td>
<p>event_*</p>
<p>rule_*</p></td>
<td><a href="#EventFields" rel="nofollow">EventFields</a></td>
<td>Набор полей, описывающих служебные атрибуты события</td>
<td><br /></td></tr>
<tr>
<td>dev_*</td>
<td><a href="#DeviceFields" rel="nofollow">DeviceFields</a></td>
<td>Набор полей, описывающих хост, с которого было получено событие.</td>
<td><br /></td></tr>
<tr>
<td>
<p>sensor_*</p>
<p>customer_*</p></td>
<td><a href="#SensorFields" rel="nofollow">SensorFields</a></td>
<td>Набор полей, описывающих агент, выполнивший генерацию события, и использованную конфигурацию.</td>
<td><br /></td></tr>
<tr>
<td>inventory_*</td>
<td><a href="#InventoryFields" rel="nofollow">InventoryFields</a></td>
<td>
<p>Набор полей, описывающих параметры группы инвентаризации конфигурационного файла агента, на базе которой был выполнен сбор инвентаризационных данных.</p>
<ul>
<li>inventory_op_type == Added при появлении новой пользовательской сессии;</li>
<li>inventory_op_type == Deleted в случае отсутствия сессии данного пользователя (учитывая TTY и IP).</li></ul></td>
<td><br /></td></tr>
<tr>
<td>usr_tgt_name</td>
<td><span style="color: rgb(23,43,77);">string</span></td>
<td>Имя пользователя</td>
<td>testuser</td></tr>
<tr>
<td>usr_tgt_id</td>
<td><span style="color: rgb(23,43,77);">number</span></td>
<td>Идентификатор пользователя</td>
<td>1016</td></tr>
<tr>
<td>usr_tgt_group_id</td>
<td><span style="color: rgb(23,43,77);">number</span></td>
<td><span style="color: rgb(23,43,77);">ID основной группы пользователя</span></td>
<td>1017</td></tr>
<tr>
<td>usr_tgt_group_name</td>
<td><span style="color: rgb(23,43,77);">string</span></td>
<td><span style="color: rgb(23,43,77);">Имя основной группы пользователя</span></td>
<td>testuser</td></tr>
<tr>
<td>usr_token_groups</td>
<td><span style="color: rgb(23,43,77);">string</span></td>
<td><span style="color: rgb(23,43,77);">Список всех групп, в которых состоит пользователь в формате<span>&nbsp;</span></span><code style="text-align: left;">id(name)(,id2(name2))*</code><span style="color: rgb(23,43,77);">.</span></td>
<td>1017(testuser),1004(admin)</td></tr>
<tr>
<td>usr_tgt_logon_time</td>
<td><span style="color: rgb(23,43,77);">string</span></td>
<td><span style="color: rgb(23,43,77);">Время входа пользователя в систему</span></td>
<td>2023-10-02T22:13:20.017</td></tr>
<tr>
<td>usr_tgt_logon_uptime</td>
<td><span style="color: rgb(23,43,77);">number</span></td>
<td><span style="color: rgb(23,43,77);">Количество секунд, прошедших с момента входа пользователя в систему до момента формирования события</span></td>
<td>1958</td></tr>
<tr>
<td>usr_tgt_*</td>
<td><span style="color: rgb(23,43,77);"><a href="#UserFields" rel="nofollow">UserFields</a></span></td>
<td>
<p style="text-align: left;">Набор полей, описывающих атрибуты пользователя</p></td>
<td><br /></td></tr>
<tr>
<td>proc_term_session_id</td>
<td>
<p><span style="color: rgb(23,43,77);">number</span></p></td>
<td>
<p><span style="color: rgb(23,43,77);">Идентификатор логон сессии (не путать с сессией процесса). Используется в loginctl для управления логин сессиями. Остается постоянным у всех дочерних процессов логин сессии, не зависит от создания новых сессий процессов (setsid).</span></p>
<p>Получение</p>
<ul>
<li>loginctl list-sessions</li>
<li>cat /proc/$pid/<a style="letter-spacing: 0.0px;" href="https://dri.freedesktop.org/docs/drm/admin-guide/abi-stable.html#audit-login-session-id" class="external-link">sessionid</a></li>
<li><a class="external-link" style="letter-spacing: 0.0px;" href="https://man7.org/linux/man-pages/man3/audit_get_session.3.html">uin32_t audit_get_session(void);</a></li></ul></td>
<td><span style="color: rgb(23,43,77);">14673</span></td></tr>
<tr>
<td><span style="color: rgb(52,55,65);">proc_term_name</span></td>
<td><span style="color: rgb(23,43,77);text-decoration: none;"><span style="color: rgb(23,43,77);">string</span></span></td>
<td><span style="color: rgb(23,43,77);text-decoration: none;"><span style="color: rgb(23,43,77);">Имя TTY устройства, присвоенного пользовательской сессии</span></span></td>
<td><span style="color: rgb(0,0,0);">pts/0</span></td></tr>
<tr>
<td><span style="color: rgb(52,55,65);">net_src_ipv4</span></td>
<td style="text-align: left;"><span style="color: rgb(23,43,77);">string</span></td>
<td style="text-align: left;">IPv4-адрес источника подключения в случае, если вход выполнялся по SSH</td>
<td><span style="color: rgb(0,0,0);">10.10.10.137</span></td></tr>
<tr>
<td><span style="color: rgb(52,55,65);">net_src_ipv6</span></td>
<td><span style="color: rgb(23,43,77);">string</span></td>
<td>IPv6-адрес источника подключения в случае, если вход выполнялся по SSH</td>
<td><span style="color: rgb(0,0,0);">fe80::6860:da10:6db5:c80a</span></td></tr>
<tr>
<td><span style="color: rgb(52,55,65);">net_src_hostname</span></td>
<td><span style="color: rgb(23,43,77);">string</span></td>
<td>Имя хоста-источника подключения в случае, если вход выполнялся по SSH, полученное путём обратно DNS-резолва IP-адреса источника подключниея</td>
<td><span style="color: rgb(0,0,0);">server.domain.com</span></td></tr>
<tr>
<td><span style="color: rgb(52,55,65);">auth_type</span></td>
<td>
<p style="text-align: left;"><span style="color: rgb(23,43,77);text-decoration: none;"><span style="color: rgb(23,43,77);">string</span></span></p></td>
<td>
<p style="text-align: left;"><span style="color: rgb(23,43,77);text-decoration: none;">Тип использовавшейся SSH аутентификации.</span></p>
<p style="text-align: left;"><span style="color: rgb(23,43,77);text-decoration: none;">Возможные значения:</span></p>
<ul style="text-align: left;">
<li><code><span style="color: rgb(51,51,51);text-decoration: none;"><span class="line" style="text-decoration: none;" lang="go"><span class="s">Password</span></span></span></code><span style="color: rgb(51,51,51);text-decoration: none;"><span class="line" style="text-decoration: none;" lang="go"><span class="s">,</span></span></span></li>
<li><code><span style="color: rgb(51,51,51);text-decoration: none;"><span class="line" style="text-decoration: none;" lang="go"><span class="s">PublicKey</span></span></span></code><span style="color: rgb(51,51,51);text-decoration: none;"><span class="line" style="text-decoration: none;" lang="go"><span class="s">.</span></span></span></li></ul>
<p style="text-align: left;">Заполняется только в случае, если пользовательская сессия создана в результате подключения по SSH.</p></td>
<td><span style="color: rgb(0,0,0);">PublicKey</span></td></tr>
<tr>
<td>
<p><span style="color: rgb(52,55,65);">auth_key_*</span></p></td>
<td><span style="color: rgb(23,43,77);"><a href="#SSHAuthFields" rel="nofollow">SSHAuthFields</a></span></td>
<td>
<p style="text-align: left;">Набор полей, описывающих параметры SSH аутентификации.&nbsp;</p>
<p style="text-align: left;">Присутствует только в случае, если пользовательская сессия создана в результате подключения по SSH.</p></td>
<td><span style="color: rgb(0,0,0);"><br /></span></td></tr>
<tr>
<td>
<p>auth_wtmp_*</p>
<p>auth_btmp_*</p></td>
<td style="text-align: left;"><a href="#LogonHistoryFields" rel="nofollow">LogonHistoryFields</a></td>
<td style="text-align: left;">
<p style="text-align: left;">Набор полей, описывающих исторические данные по количеству логонов.&nbsp;</p>
<p style="text-align: left;">Если параметр<span> конфигурационного файла EDR </span><code>providers: audit:&nbsp;logonHistoryWindow</code><span>&nbsp;</span><span style="color: rgb(23,43,77);">принимает нулевое значение, поля<span>&nbsp;</span><code>auth_btmp_*</code><span>&nbsp;</span>в событии не отражаются.</span></p></td>
<td><br /></td></tr></tbody></table>
<h1>Инвентаризация истории входов</h1>
<h2>LogonHistorySuccess</h2>
<p>Событие генерируется на каждую запись из файла wtmp (история успешных входов в систему, перезагрузок и завершений работы хосты).</p>
<table class="fixed-width wrapped" style="width: 82.1602%;"><colgroup><col style="width: 14.1802%;" /><col style="width: 12.6292%;" /><col style="width: 37.223%;" /><col style="width: 35.9675%;" /></colgroup>
<tbody>
<tr>
<th style="text-align: center;">
<p>Поле</p></th>
<th style="text-align: center;">
<p>Тип</p></th>
<th style="text-align: center;">
<p>Описание</p></th>
<th style="text-align: center;">
<p>Пример значения</p></th></tr>
<tr>
<td>
<p>event_id</p></td>
<td>number</td>
<td>
<p>179</p></td>
<td><br /></td></tr>
<tr>
<td>
<p>event_type</p></td>
<td><span style="color: rgb(23,43,77);text-decoration: none;"><span style="color: rgb(23,43,77);">string</span></span></td>
<td>LogonHistorySuccess</td>
<td><br /></td></tr>
<tr>
<td>
<p>event_type_vendor</p></td>
<td><span style="color: rgb(23,43,77);text-decoration: none;"><span style="color: rgb(23,43,77);">string</span></span></td>
<td>
<p>UserLogonHistoryFound</p></td>
<td><br /></td></tr>
<tr>
<td>
<p>event_*</p>
<p>rule_*</p></td>
<td><a href="#EventFields" rel="nofollow">EventFields</a></td>
<td>Набор полей, описывающих служебные атрибуты события</td>
<td><br /></td></tr>
<tr>
<td>dev_*</td>
<td><a href="#DeviceFields" rel="nofollow">DeviceFields</a></td>
<td>Набор полей, описывающих хост, с которого было получено событие.</td>
<td><br /></td></tr>
<tr>
<td>
<p>sensor_*</p>
<p>customer_*</p></td>
<td><a href="#SensorFields" rel="nofollow">SensorFields</a></td>
<td>Набор полей, описывающих агент, выполнивший генерацию события, и использованную конфигурацию.</td>
<td><br /></td></tr>
<tr>
<td>inventory_*</td>
<td><a href="#InventoryFields" rel="nofollow">InventoryFields</a></td>
<td>Набор полей, описывающих параметры группы инвентаризации конфигурационного файла агента, на базе которой был выполнен сбор инвентаризационных данных.</td>
<td><br /></td></tr>
<tr>
<td>usr_tgt_name</td>
<td><span style="color: rgb(23,43,77);">string</span></td>
<td>Имя пользователя</td>
<td>testuser</td></tr>
<tr>
<td>usr_tgt_id</td>
<td><span style="color: rgb(23,43,77);">number</span></td>
<td>Идентификатор пользователя</td>
<td>1016</td></tr>
<tr>
<td>usr_tgt_group_id</td>
<td><span style="color: rgb(23,43,77);">number</span></td>
<td><span style="color: rgb(23,43,77);">ID основной группы пользователя</span></td>
<td>1017</td></tr>
<tr>
<td>usr_tgt_group_name</td>
<td><span style="color: rgb(23,43,77);">string</span></td>
<td><span style="color: rgb(23,43,77);">Имя основной группы пользователя</span></td>
<td>testuser</td></tr>
<tr>
<td>usr_token_groups</td>
<td><span style="color: rgb(23,43,77);">string</span></td>
<td><span style="color: rgb(23,43,77);">Список всех групп, в которых состоит пользователь в формате<span>&nbsp;</span></span><code style="text-align: left;">id(name)(,id2(name2))*</code><span style="color: rgb(23,43,77);">.</span></td>
<td>1017(testuser),1004(admin)</td></tr>
<tr>
<td>usr_tgt_logon_time</td>
<td><span style="color: rgb(23,43,77);">string</span></td>
<td><span style="color: rgb(23,43,77);">Время входа пользователя в систему</span></td>
<td>2023-10-02T22:13:20.017</td></tr>
<tr>
<td>proc_term_session_id</td>
<td>
<p><span style="color: rgb(23,43,77);">number</span></p></td>
<td>
<p><span style="color: rgb(23,43,77);">Идентификатор логон сессии (не путать с сессией процесса). Используется в loginctl для управления логин сессиями. Остается постоянным у всех дочерних процессов логин сессии, не зависит от создания новых сессий процессов (setsid).</span></p>
<p>Получение</p>
<ul>
<li>loginctl list-sessions</li>
<li>cat /proc/$pid/<a class="external-link" href="https://dri.freedesktop.org/docs/drm/admin-guide/abi-stable.html#audit-login-session-id">sessionid</a></li>
<li><a class="external-link" href="https://man7.org/linux/man-pages/man3/audit_get_session.3.html">uin32_t audit_get_session(void);</a></li></ul></td>
<td><span style="color: rgb(23,43,77);">14673</span></td></tr>
<tr>
<td><span style="color: rgb(52,55,65);">proc_term_name</span></td>
<td><span style="color: rgb(23,43,77);text-decoration: none;"><span style="color: rgb(23,43,77);">string</span></span></td>
<td><span style="color: rgb(23,43,77);text-decoration: none;"><span style="color: rgb(23,43,77);">Имя TTY устройства, присвоенного пользовательской сессии</span></span></td>
<td><span style="color: rgb(0,0,0);">pts/0</span></td></tr>
<tr>
<td><span style="color: rgb(52,55,65);">net_src_ipv4</span></td>
<td style="text-align: left;"><span style="color: rgb(23,43,77);">string</span></td>
<td style="text-align: left;">IPv4-адрес источника подключения в случае, если вход выполнялся по SSH</td>
<td><span style="color: rgb(0,0,0);">10.10.10.137</span></td></tr>
<tr>
<td><span style="color: rgb(52,55,65);">net_src_ipv6</span></td>
<td><span style="color: rgb(23,43,77);">string</span></td>
<td>IPv6-адрес источника подключения в случае, если вход выполнялся по SSH</td>
<td><span style="color: rgb(0,0,0);">fe80::6860:da10:6db5:c80a</span></td></tr>
<tr>
<td><span style="color: rgb(52,55,65);">op_id</span></td>
<td><span style="color: rgb(23,43,77);">number</span></td>
<td><span style="color: rgb(23,43,77);">Тип структуры записи utmp (<a href="https://man7.org/linux/man-pages/man5/utmp.5.html">https://man7.org/linux/man-pages/man5/utmp.5.html</a>). Возможные значения - 0-9</span></td>
<td><span style="color: rgb(0,0,0);">7</span></td></tr>
<tr>
<td><span style="color: rgb(52,55,65);">op_type</span></td>
<td>
<p><span style="color: rgb(23,43,77);">string</span></p></td>
<td>
<p>Строковое представление типа <span style="color: rgb(23,43,77);">структуры записи utmp (<a href="https://man7.org/linux/man-pages/man5/utmp.5.html">https://man7.org/linux/man-pages/man5/utmp.5.html</a>):</span></p>
<ul>
<li><span style="color: rgb(23,43,77);">EMPTY - запись не содержит корректной информации</span></li>
<li><span style="color: rgb(23,43,77);">RUN_LVL - изменение уровня выполнения (см. init(8))</span></li>
<li><span style="color: rgb(23,43,77);">BOOT_TIME - время загрузка системы</span></li>
<li><span style="color: rgb(23,43,77);">NEW_TIME - время после изменения часов системы</span></li>
<li><span style="color: rgb(23,43,77);">OLD_TIME - время до изменения часов системы</span></li>
<li><span style="color: rgb(23,43,77);">INIT_PROCESS - процесс, запущенный init(8)</span></li>
<li><span style="color: rgb(23,43,77);">LOGIN_PROCESS&nbsp; - процесс-лидер сеанса для пользовательского входа</span></li>
<li><span style="color: rgb(23,43,77);">USER_PROCESS - нормальный процесс</span></li>
<li><span style="color: rgb(23,43,77);">DEAD_PROCESS - завершённый процесс</span></li>
<li><span style="color: rgb(23,43,77);">ACCOUNTING&nbsp; - данный тип записи не используется</span></li></ul></td>
<td><span style="color: rgb(0,0,0);">USER_PROCESS</span></td></tr>
<tr>
<td><span style="color: rgb(52,55,65);">file_line</span></td>
<td><span style="color: rgb(23,43,77);">number</span></td>
<td><span style="color: rgb(23,43,77);">Порядковый номер записи в инвентаризуемом файле (wtmp)</span></td>
<td><span style="color: rgb(0,0,0);">10</span></td></tr>
<tr>
<td><span style="color: rgb(52,55,65);">file_lines</span></td>
<td><span style="color: rgb(23,43,77);">number</span></td>
<td><span style="color: rgb(23,43,77);">Общее количество записей в инвентаризуемом файле (wtmp)</span></td>
<td><span style="color: rgb(0,0,0);">1345</span></td></tr>
<tr>
<td><span style="color: rgb(52,55,65);">file_crtime</span></td>
<td>
<p style="text-align: left;"><span style="color: rgb(23,43,77);">string</span></p></td>
<td>
<p style="text-align: left;">Время создания файлового объекта<span>&nbsp;</span>(wtmp) в формате<span>&nbsp;</span><code>ISO8601</code>. Доступно в <span style="color: rgb(23,43,77);">Linux<span>&nbsp;</span></span><span style="color: rgb(48,48,48);text-decoration: none;">4.11+ (<a class="external-link" href="https://man7.org/linux/man-pages/man2/statx.2.html#VERSIONS">ref</a>).</span></p></td>
<td><span style="color: rgb(0,0,0);"><span style="color: rgb(23,43,77);">2021-07-28T03:04:59.478</span></span></td></tr>
<tr>
<td><span style="color: rgb(52,55,65);">file_atime</span></td>
<td><span style="color: rgb(23,43,77);">string</span></td>
<td><span style="color: rgb(23,43,77);">Время последнего доступа к файловому объекту (wtmp) в формате</span><span style="color: rgb(23,43,77);">&nbsp;</span><code style="text-align: left;">ISO8601</code><span style="color: rgb(23,43,77);">.</span></td>
<td><span style="color: rgb(0,0,0);"><span style="color: rgb(23,43,77);">2021-07-29T10:49:30.001</span></span></td></tr>
<tr>
<td><span style="color: rgb(52,55,65);">file_mtime</span></td>
<td><span style="color: rgb(23,43,77);">string</span></td>
<td><span style="color: rgb(23,43,77);">Время последнего изменения файлового объекта (wtmp) в формате&nbsp;<code style="text-align: left;">ISO8601</code></span></td>
<td><span style="color: rgb(0,0,0);"><span style="color: rgb(23,43,77);">2021-07-28T03:05:59.478</span></span></td></tr>
<tr>
<td><span style="color: rgb(52,55,65);">file_age</span></td>
<td>
<p><span style="color: rgb(23,43,77);">number</span></p></td>
<td>
<p>Возраст <span style="color: rgb(23,43,77);">файлового объекта (wtmp) </span><span style="color: rgb(23,43,77);">- количество секунд с момента создания файла до формирования события</span></p></td>
<td><span style="color: rgb(0,0,0);"><span style="color: rgb(23,43,77);">657</span></span></td></tr>
<tr>
<td><span style="color: rgb(52,55,65);">file_mage</span></td>
<td>
<p><span style="color: rgb(23,43,77);">number</span></p></td>
<td>
<p><span style="color: rgb(23,43,77);">Количество секунд с момента последнего изменения файлового объекта (wtmp) </span><span style="letter-spacing: 0.0px;">до формирования события</span></p></td>
<td><span style="color: rgb(0,0,0);"><span style="color: rgb(23,43,77);">2443</span></span></td></tr></tbody></table>
<h2>LogonHistoryFailure</h2>
<p>Событие генерируется на каждую запись из файла btmp (история неуспешных попыток входа в систему).</p>
<table class="fixed-width wrapped" style="width: 82.7063%;"><colgroup><col style="width: 13.6464%;" /><col style="width: 13.573%;" /><col style="width: 36.9772%;" /><col style="width: 35.73%;" /></colgroup>
<tbody>
<tr>
<th style="text-align: center;">
<p>Поле</p></th>
<th style="text-align: center;">
<p>Тип</p></th>
<th style="text-align: center;">
<p>Описание</p></th>
<th style="text-align: center;">
<p>Пример значения</p></th></tr>
<tr>
<td>
<p>event_id</p></td>
<td>number</td>
<td>
<p>180</p></td>
<td><br /></td></tr>
<tr>
<td>
<p>event_type</p></td>
<td><span style="color: rgb(23,43,77);text-decoration: none;"><span style="color: rgb(23,43,77);">string</span></span></td>
<td>LogonHistoryFailure</td>
<td><br /></td></tr>
<tr>
<td>
<p>event_type_vendor</p></td>
<td><span style="color: rgb(23,43,77);text-decoration: none;"><span style="color: rgb(23,43,77);">string</span></span></td>
<td>
<p>UserLogonFailHistoryFound</p></td>
<td><br /></td></tr>
<tr>
<td>
<p>event_*</p>
<p>rule_*</p></td>
<td><a href="#EventFields" rel="nofollow">EventFields</a></td>
<td>Набор полей, описывающих служебные атрибуты события</td>
<td><br /></td></tr>
<tr>
<td>dev_*</td>
<td><a href="#DeviceFields" rel="nofollow">DeviceFields</a></td>
<td>Набор полей, описывающих хост, с которого было получено событие.</td>
<td><br /></td></tr>
<tr>
<td>
<p>sensor_*</p>
<p>customer_*</p></td>
<td><a href="#SensorFields" rel="nofollow">SensorFields</a></td>
<td>Набор полей, описывающих агент, выполнивший генерацию события, и использованную конфигурацию.</td>
<td><br /></td></tr>
<tr>
<td>inventory_*</td>
<td><a href="#InventoryFields" rel="nofollow">InventoryFields</a></td>
<td>Набор полей, описывающих параметры группы инвентаризации конфигурационного файла агента, на базе которой был выполнен сбор инвентаризационных данных.</td>
<td><br /></td></tr>
<tr>
<td>usr_tgt_name</td>
<td>string</td>
<td>Имя пользователя</td>
<td>testuser</td></tr>
<tr>
<td>usr_tgt_id</td>
<td><span style="color: rgb(23,43,77);">number</span></td>
<td>Идентификатор пользователя</td>
<td>1016</td></tr>
<tr>
<td>usr_tgt_group_id</td>
<td><span style="color: rgb(23,43,77);">number</span></td>
<td><span style="color: rgb(23,43,77);">ID основной группы пользователя</span></td>
<td>1017</td></tr>
<tr>
<td>usr_tgt_group_name</td>
<td><span style="color: rgb(23,43,77);">string</span></td>
<td><span style="color: rgb(23,43,77);">Имя основной группы пользователя</span></td>
<td>testuser</td></tr>
<tr>
<td>usr_token_groups</td>
<td><span style="color: rgb(23,43,77);">string</span></td>
<td><span style="color: rgb(23,43,77);">Список всех групп, в которых состоит пользователь в формате<span>&nbsp;</span></span><code style="text-align: left;">id(name)(,id2(name2))*</code><span style="color: rgb(23,43,77);">.</span></td>
<td>1017(testuser),1004(admin)</td></tr>
<tr>
<td>usr_tgt_logon_time</td>
<td><span style="color: rgb(23,43,77);">string</span></td>
<td><span style="color: rgb(23,43,77);">Время попытки входа пользователя в систему</span></td>
<td>2023-10-02T22:13:20.017</td></tr>
<tr>
<td><span style="color: rgb(52,55,65);">proc_term_name</span></td>
<td><span style="color: rgb(23,43,77);text-decoration: none;"><span style="color: rgb(23,43,77);">string</span></span></td>
<td><span style="color: rgb(23,43,77);text-decoration: none;"><span style="color: rgb(23,43,77);">Имя TTY устройства, присвоенного пользовательской сессии</span></span></td>
<td><span style="color: rgb(0,0,0);">pts/0</span></td></tr>
<tr>
<td><span style="color: rgb(52,55,65);">net_src_ipv4</span></td>
<td style="text-align: left;">string</td>
<td style="text-align: left;">IPv4-адрес источника попытки подключения в случае, если вход выполнялся по SSH</td>
<td><span style="color: rgb(0,0,0);">10.10.10.137</span></td></tr>
<tr>
<td><span style="color: rgb(52,55,65);">net_src_ipv6</span></td>
<td>string</td>
<td>IPv6-адрес источника попытки подключения в случае, если вход выполнялся по SSH</td>
<td><span style="color: rgb(0,0,0);">fe80::6860:da10:6db5:c80a</span></td></tr>
<tr>
<td><span style="color: rgb(52,55,65);">op_id</span></td>
<td><span style="color: rgb(23,43,77);">number</span></td>
<td><span style="color: rgb(23,43,77);">Тип структуры записи btmp (<a href="https://man7.org/linux/man-pages/man5/utmp.5.html">https://man7.org/linux/man-pages/man5/utmp.5.html</a>). Возможные значения - 0-9</span></td>
<td><span style="color: rgb(0,0,0);">7</span></td></tr>
<tr>
<td><span style="color: rgb(52,55,65);">op_type</span></td>
<td>
<p>string</p></td>
<td>
<p>Строковое представление типа <span style="color: rgb(23,43,77);">структуры записи utmp (<a href="https://man7.org/linux/man-pages/man5/utmp.5.html">https://man7.org/linux/man-pages/man5/utmp.5.html</a>):</span></p>
<ul>
<li><span style="color: rgb(23,43,77);">EMPTY - запись не содержит корректной информации</span></li>
<li><span style="color: rgb(23,43,77);">RUN_LVL - изменение уровня выполнения (см. init(8))</span></li>
<li><span style="color: rgb(23,43,77);">BOOT_TIME - время загрузка системы</span></li>
<li><span style="color: rgb(23,43,77);">NEW_TIME - время после изменения часов системы</span></li>
<li><span style="color: rgb(23,43,77);">OLD_TIME - время до изменения часов системы</span></li>
<li><span style="color: rgb(23,43,77);">INIT_PROCESS - процесс, запущенный init(8)</span></li>
<li><span style="color: rgb(23,43,77);">LOGIN_PROCESS&nbsp; - процесс-лидер сеанса для пользовательского входа</span></li>
<li><span style="color: rgb(23,43,77);">USER_PROCESS - нормальный процесс</span></li>
<li><span style="color: rgb(23,43,77);">DEAD_PROCESS - завершённый процесс</span></li>
<li><span style="color: rgb(23,43,77);">ACCOUNTING&nbsp; - данный тип записи не используется</span></li></ul></td>
<td><span style="color: rgb(0,0,0);">USER_PROCESS</span></td></tr>
<tr>
<td><span style="color: rgb(52,55,65);">file_line</span></td>
<td><span style="color: rgb(23,43,77);">number</span></td>
<td><span style="color: rgb(23,43,77);">Порядковый номер записи в инвентаризуемом файле (btmp)</span></td>
<td><span style="color: rgb(0,0,0);">10</span></td></tr>
<tr>
<td><span style="color: rgb(52,55,65);">file_lines</span></td>
<td><span style="color: rgb(23,43,77);">number</span></td>
<td><span style="color: rgb(23,43,77);">Общее количество записей в инвентаризуемом файле (btmp)</span></td>
<td><span style="color: rgb(0,0,0);">1345</span></td></tr>
<tr>
<td><span style="color: rgb(52,55,65);">file_crtime</span></td>
<td>
<p style="text-align: left;">string</p></td>
<td>
<p style="text-align: left;">Время создания файлового объекта<span>&nbsp;</span>(<span style="color: rgb(23,43,77);">btmp</span>) в формате<span>&nbsp;</span><code>ISO8601</code>. Доступно в <span style="color: rgb(23,43,77);">Linux<span>&nbsp;</span></span><span style="color: rgb(48,48,48);text-decoration: none;">4.11+ (<a class="external-link" href="https://man7.org/linux/man-pages/man2/statx.2.html#VERSIONS">ref</a>).</span></p></td>
<td><span style="color: rgb(0,0,0);"><span style="color: rgb(23,43,77);">2021-07-28T03:04:59.478</span></span></td></tr>
<tr>
<td><span style="color: rgb(52,55,65);">file_atime</span></td>
<td><span style="color: rgb(23,43,77);">string</span></td>
<td><span style="color: rgb(23,43,77);">Время последнего доступа к файловому объекту (btmp) в формате</span><span style="color: rgb(23,43,77);">&nbsp;</span><code style="text-align: left;">ISO8601</code><span style="color: rgb(23,43,77);">.</span></td>
<td><span style="color: rgb(0,0,0);"><span style="color: rgb(23,43,77);">2021-07-29T10:49:30.001</span></span></td></tr>
<tr>
<td><span style="color: rgb(52,55,65);">file_mtime</span></td>
<td><span style="color: rgb(23,43,77);">string</span></td>
<td><span style="color: rgb(23,43,77);">Время последнего изменения файлового объекта (btmp) в формате <code style="text-align: left;">ISO8601</code></span></td>
<td><span style="color: rgb(0,0,0);"><span style="color: rgb(23,43,77);">2021-07-28T03:05:59.478</span></span></td></tr>
<tr>
<td><span style="color: rgb(52,55,65);">file_age</span></td>
<td>
<p><span style="color: rgb(23,43,77);">number</span></p></td>
<td>
<p>Возраст <span style="color: rgb(23,43,77);">файлового объекта (btmp) </span><span style="color: rgb(23,43,77);">- количество секунд с момента создания файла до формирования события</span></p></td>
<td><span style="color: rgb(0,0,0);"><span style="color: rgb(23,43,77);">657</span></span></td></tr>
<tr>
<td><span style="color: rgb(52,55,65);">file_mage</span></td>
<td>
<p><span style="color: rgb(23,43,77);">number</span></p></td>
<td>
<p><span style="color: rgb(23,43,77);">Количество секунд с момента последнего изменения файлового объекта (btmp) </span><span>до формирования события</span></p></td>
<td><span style="color: rgb(0,0,0);"><span style="color: rgb(23,43,77);">2443</span></span></td></tr></tbody></table>
<h1>Инвентаризация программного обеспечения</h1>
<h2>AppInfo</h2>
<h3>DEB/RPM</h3>
<p>Информация о пакете, обнаруженном в процессе сбора данных. Событие генерируется для DEB и RPM пакетов.</p>
<table class="fixed-width wrapped" style="width: 82.4636%;"><colgroup><col style="width: 13.6865%;" /><col style="width: 13.3186%;" /><col style="width: 36.4974%;" /><col style="width: 36.4974%;" /></colgroup>
<tbody>
<tr>
<th style="text-align: center;">
<p>Поле</p></th>
<th style="text-align: center;">
<p>Тип</p></th>
<th style="text-align: center;">
<p>Описание</p></th>
<th style="text-align: center;">
<p>Пример значения</p></th></tr>
<tr>
<td>
<p>event_id</p></td>
<td>number</td>
<td>
<p>400</p></td>
<td><br /></td></tr>
<tr>
<td>
<p>event_type</p></td>
<td><span style="color: rgb(23,43,77);text-decoration: none;"><span style="color: rgb(23,43,77);">string</span></span></td>
<td>AppInfo</td>
<td><br /></td></tr>
<tr>
<td>
<p>event_type_vendor</p></td>
<td><span style="color: rgb(23,43,77);text-decoration: none;"><span style="color: rgb(23,43,77);">string</span></span></td>
<td>
<p>PackageFound</p></td>
<td><br /></td></tr>
<tr>
<td>
<p>event_*</p>
<p>rule_*</p></td>
<td><a href="#EventFields" rel="nofollow">EventFields</a></td>
<td>Набор полей, описывающих служебные атрибуты события</td>
<td><br /></td></tr>
<tr>
<td>dev_*</td>
<td><a href="#DeviceFields" rel="nofollow">DeviceFields</a></td>
<td>Набор полей, описывающих хост, с которого было получено событие.</td>
<td><br /></td></tr>
<tr>
<td>
<p>sensor_*</p>
<p>customer_*</p></td>
<td><a href="#SensorFields" rel="nofollow">SensorFields</a></td>
<td>Набор полей, описывающих агент, выполнивший генерацию события, и использованную конфигурацию.</td>
<td><br /></td></tr>
<tr>
<td>inventory_*</td>
<td><a href="#InventoryFields" rel="nofollow">InventoryFields</a></td>
<td>Набор полей, описывающих параметры группы инвентаризации конфигурационного файла агента, на базе которой был выполнен сбор инвентаризационных данных.</td>
<td><br /></td></tr>
<tr>
<td>app_productname</td>
<td>string</td>
<td>Имя пакета.</td>
<td>gnupg-utils</td></tr>
<tr>
<td>app_type</td>
<td>
<p style="text-align: left;">string</p></td>
<td>
<p style="text-align: left;">Тип пакета.</p>
<p style="text-align: left;">Возможные значения:</p>
<ul style="text-align: left;">
<li><code>deb</code>,</li>
<li><code>rpm</code>.</li></ul></td>
<td>rpm</td></tr>
<tr>
<td>app_version</td>
<td>string</td>
<td>Версия пакета.</td>
<td>2.2.12-1+deb10u1</td></tr>
<tr>
<td>app_arch</td>
<td>string</td>
<td>Архитектура пакета.</td>
<td>amd64</td></tr>
<tr>
<td>app_description</td>
<td>string</td>
<td>Описание пакета.</td>
<td>GNU privacy guard - utility programs\n GnuPG is GNU's tool for secure communication ...</td></tr>
<tr>
<td>app_companyname</td>
<td>string</td>
<td>Мэинтейнер пакета.</td>
<td>Debian DNS Team &lt;team+dns@<a href="http://tracker.debian.org">tracker.debian.org</a>&gt;</td></tr>
<tr>
<td>app_origin_url</td>
<td>string</td>
<td>Ссылка на &quot;домашнюю страницу&quot; пакета.</td>
<td><a href="https://www.gnupg.org/">https://www.gnupg.org/</a></td></tr>
<tr>
<td>app_size</td>
<td>number</td>
<td>Размер установленного пакета в байтах.</td>
<td><span style="color: rgb(0,0,0);">1898496</span></td></tr>
<tr>
<td>app_mtime</td>
<td style="text-align: left;">
<p>string</p></td>
<td style="text-align: left;">
<p>Время последнего изменения пакета в формате ISO8601.</p>
<p>Для RPM-пакетов содержит время установки пакета (Installtime).</p>
<p>Для DEB-пакетов (dpkg &gt;= 1.19.3) содержит время установки/обновления (db-fsys:Last-Modified).</p></td>
<td>2021-04-19T10:24:09.000</td></tr>
<tr>
<td>app_license_type</td>
<td>
<p>string</p></td>
<td>
<p>Лицензия, под которой распространяется ПО в составе пакета.</p>
<p>Доступно только для RPM пакетов.</p></td>
<td>MPLv2.0</td></tr>
<tr>
<td>dev_os_family</td>
<td>string</td>
<td>ID дистрибутива ОС.</td>
<td><span style="color: rgb(0,0,0);">ubuntu</span></td></tr>
<tr>
<td>dev_os_version</td>
<td>string</td>
<td>ID версии ОС.</td>
<td><code>22.04</code></td></tr></tbody></table>
<h3>Python/Ruby/NPM</h3>
<p>Событие генерируется на обнаруженный в ходе инвентаризации Python v2/Python v3/Ruby/NPM-пакет</p>
<table class="fixed-width wrapped" style="width: 81.6996%;"><colgroup><col style="width: 12.6031%;" /><col style="width: 11.5024%;" /><col style="width: 38.6902%;" /><col style="width: 37.2041%;" /></colgroup>
<tbody>
<tr>
<th style="text-align: center;">
<p>Поле</p></th>
<th style="text-align: center;">
<p>Тип</p></th>
<th style="text-align: center;">
<p>Описание</p></th>
<th style="text-align: center;">
<p>Пример значения</p></th></tr>
<tr>
<td>
<p>event_id</p></td>
<td>number</td>
<td>
<p>400</p></td>
<td><br /></td></tr>
<tr>
<td>
<p>event_type</p></td>
<td><span style="color: rgb(23,43,77);text-decoration: none;"><span style="color: rgb(23,43,77);">string</span></span></td>
<td>AppInfo</td>
<td><br /></td></tr>
<tr>
<td>
<p>event_type_vendor</p></td>
<td><span style="color: rgb(23,43,77);text-decoration: none;"><span style="color: rgb(23,43,77);">string</span></span></td>
<td>
<p>PackageFound</p></td>
<td><br /></td></tr>
<tr>
<td>
<p>event_*</p>
<p>rule_*</p></td>
<td><a href="#EventFields" rel="nofollow">EventFields</a></td>
<td>Набор полей, описывающих служебные атрибуты события</td>
<td><br /></td></tr>
<tr>
<td>dev_*</td>
<td><a href="#DeviceFields" rel="nofollow">DeviceFields</a></td>
<td>Набор полей, описывающих хост, с которого было получено событие.</td>
<td><br /></td></tr>
<tr>
<td>
<p>sensor_*</p>
<p>customer_*</p></td>
<td><a href="#SensorFields" rel="nofollow">SensorFields</a></td>
<td>Набор полей, описывающих агент, выполнивший генерацию события, и использованную конфигурацию.</td>
<td><br /></td></tr>
<tr>
<td>inventory_*</td>
<td><a href="#InventoryFields" rel="nofollow">InventoryFields</a></td>
<td>Набор полей, описывающих параметры группы инвентаризации конфигурационного файла агента, на базе которой был выполнен сбор инвентаризационных данных.</td>
<td><br /></td></tr>
<tr>
<td>app_productname</td>
<td>string</td>
<td>Имя пакета.</td>
<td>gnupg-utils</td></tr>
<tr>
<td>app_type</td>
<td>
<p style="text-align: left;">string</p></td>
<td>
<p style="text-align: left;">Тип пакета.</p>
<p style="text-align: left;">Возможные значения:</p>
<ul>
<li>python</li>
<li>ruby</li>
<li>npm</li></ul></td>
<td>
<p>python</p></td></tr>
<tr>
<td>app_version</td>
<td>string</td>
<td>Версия пакета (на текущий момент заполняется только для tuby и npm).</td>
<td>2.2.12-1+deb10u1</td></tr></tbody></table>
<h2>AppRepoInfo</h2>
<p><span style="color: rgb(23,43,77);">Событие генерируется на каджый репозиторий, обнаруженный в конфигурации пакетного менеджера. Основано на поиске строковых паттернов в заданных текстовых файлах (/etc/apt/sources.list, /etc/apt/sources.list.d/*.list, /etc/yum.conf, /etc/yum.repos.d/*.repo)</span></p>
<table class="fixed-width wrapped" style="width: 84.6673%;"><colgroup><col style="width: 9.66542%;" /><col style="width: 9.02815%;" /><col style="width: 31.3861%;" /><col style="width: 49.8673%;" /></colgroup>
<thead>
<tr>
<th style="text-align: center;">
<p>Поле</p></th>
<th style="text-align: center;">
<p>Тип</p></th>
<th style="text-align: center;">
<p>Описание</p></th>
<th style="text-align: center;">
<p>Пример значения</p></th></tr></thead>
<tbody>
<tr>
<td style="text-align: left;">
<p>event_id</p></td>
<td style="text-align: left;">number</td>
<td style="text-align: left;">404</td>
<td style="text-align: left;"><br /></td></tr>
<tr>
<td style="text-align: left;">
<p>event_type</p></td>
<td style="text-align: left;"><span style="color: rgb(23,43,77);text-decoration: none;"><span style="color: rgb(23,43,77);">string</span></span></td>
<td style="text-align: left;">AppRepoInfo</td>
<td style="text-align: left;"><br /></td></tr>
<tr>
<td style="text-align: left;">
<p>event_type_vendor</p></td>
<td style="text-align: left;"><span style="color: rgb(23,43,77);text-decoration: none;"><span style="color: rgb(23,43,77);">string</span></span></td>
<td style="text-align: left;">LineInFileFound</td>
<td style="text-align: left;"><br /></td></tr>
<tr>
<td style="text-align: left;">
<p>event_*</p>
<p>rule_*</p></td>
<td style="text-align: left;"><a href="#EventFields">EventFields</a></td>
<td style="text-align: left;">Набор полей, описывающих служебные атрибуты события</td>
<td style="text-align: left;"><br /></td></tr>
<tr>
<td style="text-align: left;">dev_*</td>
<td style="text-align: left;"><a href="#DeviceFields">DeviceFields</a></td>
<td style="text-align: left;">Набор полей, описывающих хост, с которого было получено событие.</td>
<td style="text-align: left;"><br /></td></tr>
<tr>
<td style="text-align: left;">
<p>sensor_*</p>
<p>customer_*</p></td>
<td style="text-align: left;"><a href="#SensorFields">SensorFields</a></td>
<td style="text-align: left;">Набор полей, описывающих агент, выполнивший генерацию события, и использованную конфигурацию.</td>
<td style="text-align: left;"><br /></td></tr>
<tr>
<td style="text-align: left;">inventory_*</td>
<td style="text-align: left;"><a href="#InventoryFields">InventoryFields</a></td>
<td style="text-align: left;">
<p>Набор полей, описывающих параметры группы инвентаризации конфигурационного файла агента, на базе которой был выполнен сбор инвентаризационных данных.</p></td>
<td style="text-align: left;"><br /></td></tr>
<tr>
<td style="text-align: left;">file_path</td>
<td style="text-align: left;">string</td>
<td style="text-align: left;">Абсолютный путь к файлу конфигурации источников пакетного менеджера</td>
<td style="text-align: left;">/etc/apt/sources.list.d/yggdrasil.list</td></tr>
<tr>
<td style="text-align: left;">file_line</td>
<td style="text-align: left;">number</td>
<td style="text-align: left;">
<p>Номер строки в файле.</p>
<p>Если в конфигурации применяется параметр last, то строки нумеруются с конца, начиная с -1, далее в порядке убывания арифметической прогрессии (пример: -1, -2, -3, -4, -5, ...).</p></td>
<td style="text-align: left;">5</td></tr>
<tr>
<td style="text-align: left;">file_lines</td>
<td style="text-align: left;">number</td>
<td style="text-align: left;">
<p>Общее количество строк в файле.</p>
<p>Если в конфигурации применяется параметр last, то LinesTotal не заполняется.</p></td>
<td style="text-align: left;">8</td></tr>
<tr>
<td style="text-align: left;">file_match_pattern</td>
<td style="text-align: left;">string</td>
<td style="text-align: left;">Паттерн, используемый для поиска в файле</td>
<td style="text-align: left;">
<p>.*</p></td></tr>
<tr>
<td style="text-align: left;">file_match</td>
<td style="text-align: left;">string</td>
<td style="text-align: left;">Содержимое строки из файла конфигурации источников пакетного менеджера</td>
<td style="text-align: left;">deb [signed-by=/usr/local/apt-keys/yggdrasil-keyring.gpg] <a href="http://neilalexander.s3.dualstack.eu-west-2.amazonaws.com/deb/">http://neilalexander.s3.dualstack.eu-west-2.amazonaws.com/deb/</a> debian yggdrasil</td></tr></tbody></table>
<h2 class="auto-cursor-target">FileCorruptInfo</h2>
<p>Событие генерируется при проверке целостности установленных пакетов. Основано на выводе команд dpkg, rpm или pacman (в зависимости от используемого на хосте пакетного менеджера), каждое событие - отдельная строка из вывода команды, обогащённая атрибутами повреждённого файла.</p>
<table class="fixed-width wrapped" style="width: 81.8795%;"><colgroup><col style="width: 9.66501%;" /><col style="width: 8.67655%;" /><col style="width: 33.0588%;" /><col style="width: 48.5448%;" /></colgroup>
<tbody>
<tr>
<th style="text-align: center;">
<p>Поле</p></th>
<th style="text-align: center;">
<p>Тип</p></th>
<th style="text-align: center;">
<p>Описание</p></th>
<th style="text-align: center;">
<p>Пример значения</p></th></tr>
<tr>
<td>
<p>event_id</p></td>
<td>number</td>
<td>162</td>
<td><br /></td></tr>
<tr>
<td>
<p>event_type</p></td>
<td><span style="color: rgb(23,43,77);text-decoration: none;"><span style="color: rgb(23,43,77);">string</span></span></td>
<td>FileCorruptInfo</td>
<td><br /></td></tr>
<tr>
<td>
<p>event_type_vendor</p></td>
<td><span style="color: rgb(23,43,77);text-decoration: none;"><span style="color: rgb(23,43,77);">string</span></span></td>
<td>CommandOutput</td>
<td><br /></td></tr>
<tr>
<td>
<p>event_*</p>
<p>rule_*</p></td>
<td><a href="#EventFields" rel="nofollow">EventFields</a></td>
<td>Набор полей, описывающих служебные атрибуты события</td>
<td><br /></td></tr>
<tr>
<td>dev_*</td>
<td><a href="#DeviceFields" rel="nofollow">DeviceFields</a></td>
<td>Набор полей, описывающих хост, с которого было получено событие.</td>
<td><br /></td></tr>
<tr>
<td>
<p>sensor_*</p>
<p>customer_*</p></td>
<td><a href="#SensorFields" rel="nofollow">SensorFields</a></td>
<td>Набор полей, описывающих агент, выполнивший генерацию события, и использованную конфигурацию.</td>
<td><br /></td></tr>
<tr>
<td>inventory_*</td>
<td><a href="#InventoryFields" rel="nofollow">InventoryFields</a></td>
<td>Набор полей, описывающих параметры группы инвентаризации конфигурационного файла агента, на базе которой был выполнен сбор инвентаризационных данных.</td>
<td><br /></td></tr>
<tr>
<td>
<p>proc_cmdline</p></td>
<td>string</td>
<td>Выполненная командная строка, инициировавшая генерацию события.</td>
<td>
<p>(type -p dpkg &gt;/dev/null &amp;&amp; `type -p dpkg` --verify | `type -p grep` -v \&quot; c \&quot;)</p>
<p>(type -p rpm &nbsp;&gt;/dev/null &amp;&amp; `type -p rpm` -Va | `type -p grep` &quot;^..5.&quot; | `type -p grep` -v &quot; &nbsp;c &quot;)</p>
<p>(type -p pacman &gt;/dev/null &amp;&amp; `type -p pacman` -Qkk 2&gt;&amp;1 | `type -p grep` &quot;warning&quot; | `type -p grep` &quot;MD5 checksum mismatch&quot;)</p></td></tr>
<tr>
<td>
<p>script_text</p></td>
<td>string</td>
<td>
<p>Очередная строка из вывода команды проверки целостности пакетов</p></td>
<td>??5?????? &nbsp; /usr/sbin/nologin</td></tr>
<tr>
<td>
<p>op_status</p></td>
<td><span style="color: rgb(23,43,77);">number</span></td>
<td>
<p>Код выхода командной строки.</p>
<p>(предупреждение) В случае, если выполнение команды было завершено по тайм-ауту (параметр конфигурации timeout), поле принимает значение -1, а к набору событий будет добавлено еще 1 событие, содержащее сообщение о принудительном завершении команды.</p></td>
<td>0</td></tr>
<tr>
<td>
<p>event_part</p></td>
<td><span style="color: rgb(23,43,77);">number</span></td>
<td>
<p>Номер очередной части вывода команды.</p>
<p>Нумерация начинается с 1 и заканчивается event_parts.</p></td>
<td>8</td></tr>
<tr>
<td>
<p>event_parts</p></td>
<td><span style="color: rgb(23,43,77);">number</span></td>
<td>
<p><span style="color: rgb(23,43,77);">Общее число частей в выводе команды.</span></p></td>
<td>15</td></tr>
<tr>
<td style="text-align: left;">file_path</td>
<td style="text-align: left;">string</td>
<td style="text-align: left;">Абсолютный путь к повреждённому файлу, извлечённый из строки вывода команды проверки целостности пакета</td>
<td style="text-align: left;">/usr/sbin/nologin</td></tr>
<tr>
<td>
<p>file_*</p></td>
<td><a href="#FileFields" rel="nofollow">FileFields</a></td>
<td>Набор атрибутов повреждённого файла, обнаруженного в ходе проверки целостности установленных пакетов, исключая информацию о принадлежности файлов к установленным пакетам (поля file_app_*) и расчёт хешей (поля file_md5, files_sha1 и file_sha256)</td>
<td><br /></td></tr></tbody></table>
<h1>Инвентаризация каталогов файловой системы</h1>
<h2 class="auto-cursor-target">FileInfo</h2>
<p>Информация о файловом объекте, обнаруженном в процессе сбора данных.</p>
<table class="fixed-width wrapped" style="width: 77.9676%;"><colgroup><col style="width: 14.4175%;" /><col style="width: 8.18916%;" /><col style="width: 38.985%;" /><col style="width: 38.4083%;" /></colgroup>
<tbody>
<tr>
<th style="text-align: center;">
<p>Поле</p></th>
<th style="text-align: center;">
<p>Тип</p></th>
<th style="text-align: center;">
<p>Описание</p></th>
<th style="text-align: center;">
<p>Пример значения</p></th></tr>
<tr>
<td>
<p>event_id</p></td>
<td>number</td>
<td>
<p>11</p></td>
<td><br /></td></tr>
<tr>
<td>
<p>event_type</p></td>
<td><span style="color: rgb(23,43,77);text-decoration: none;"><span style="color: rgb(23,43,77);">string</span></span></td>
<td>FileInfo</td>
<td><br /></td></tr>
<tr>
<td>
<p>event_type_vendor</p></td>
<td><span style="color: rgb(23,43,77);text-decoration: none;"><span style="color: rgb(23,43,77);">string</span></span></td>
<td>
<p>FileFound</p></td>
<td><br /></td></tr>
<tr>
<td>
<p>event_*</p>
<p>rule_*</p></td>
<td><a href="#EventFields" rel="nofollow">EventFields</a></td>
<td>Набор полей, описывающих служебные атрибуты события</td>
<td><br /></td></tr>
<tr>
<td>dev_*</td>
<td><a href="#DeviceFields" rel="nofollow">DeviceFields</a></td>
<td>Набор полей, описывающих хост, с которого было получено событие.</td>
<td><br /></td></tr>
<tr>
<td>
<p>sensor_*</p>
<p>customer_*</p></td>
<td><a href="#SensorFields" rel="nofollow">SensorFields</a></td>
<td>Набор полей, описывающих агент, выполнивший генерацию события, и использованную конфигурацию.</td>
<td><br /></td></tr>
<tr>
<td>inventory_*</td>
<td><a href="#InventoryFields" rel="nofollow">InventoryFields</a></td>
<td>Набор полей, описывающих параметры группы инвентаризации конфигурационного файла агента, на базе которой был выполнен сбор инвентаризационных данных.</td>
<td><br /></td></tr>
<tr>
<td>file_path</td>
<td>string</td>
<td>Путь к файловому объекту</td>
<td>/etc/file</td></tr>
<tr>
<td>file_*</td>
<td><a href="#FileFields" rel="nofollow">FileFields</a></td>
<td>Набор атрибутов файлового объекта, обнаруженного в процессе сбора данных</td>
<td><br /></td></tr>
<tr>
<td>file_yara_*</td>
<td><a href="#YaraFileFields" rel="nofollow">YaraFileFields</a></td>
<td><span style="color: rgb(23,43,77);">Набор полей, содержащих результаты yara-сканирования файла. Добавляется только в том случае, если EDR-правило, на базе которого было сформировано соответствующее событие, вызывает yara-сканирование файлового объекта</span></td>
<td><span style="color: rgb(23,43,77);"><br /></span></td></tr></tbody></table>
<h1 class="auto-cursor-target">Инвентаризация открытых файлов</h1>
<h2 class="auto-cursor-target">FileOpenInfo</h2>
<p>Событие генерируется при инвентаризации открытых файлов. Событие основано на парсинге и обогащении вывода утилиты lsof.</p>
<table class="fixed-width wrapped" style="width: 77.8777%;"><colgroup><col style="width: 14.2032%;" /><col style="width: 8.54504%;" /><col style="width: 38.5681%;" /><col style="width: 38.6836%;" /></colgroup>
<tbody>
<tr>
<th style="text-align: center;">
<p>Поле</p></th>
<th style="text-align: center;">
<p>Тип</p></th>
<th style="text-align: center;">
<p>Описание</p></th>
<th style="text-align: center;">
<p>Пример значения</p></th></tr>
<tr>
<td>
<p>event_id</p></td>
<td>number</td>
<td>
<p>162</p></td>
<td><br /></td></tr>
<tr>
<td>
<p>event_type</p></td>
<td><span style="color: rgb(23,43,77);text-decoration: none;"><span style="color: rgb(23,43,77);">string</span></span></td>
<td>FileOpenInfo</td>
<td><br /></td></tr>
<tr>
<td>
<p>event_type_vendor</p></td>
<td><span style="color: rgb(23,43,77);text-decoration: none;"><span style="color: rgb(23,43,77);">string</span></span></td>
<td>
<p>CommandOutput</p></td>
<td><br /></td></tr>
<tr>
<td>
<p>event_*</p>
<p>rule_*</p></td>
<td><a href="#EventFields" rel="nofollow">EventFields</a></td>
<td>Набор полей, описывающих служебные атрибуты события</td>
<td><br /></td></tr>
<tr>
<td>dev_*</td>
<td><a href="#DeviceFields" rel="nofollow">DeviceFields</a></td>
<td>Набор полей, описывающих хост, с которого было получено событие.</td>
<td><br /></td></tr>
<tr>
<td>
<p>sensor_*</p>
<p>customer_*</p></td>
<td><a href="#SensorFields" rel="nofollow">SensorFields</a></td>
<td>Набор полей, описывающих агент, выполнивший генерацию события, и использованную конфигурацию.</td>
<td><br /></td></tr>
<tr>
<td>inventory_*</td>
<td><a href="#InventoryFields" rel="nofollow">InventoryFields</a></td>
<td>Набор полей, описывающих параметры группы инвентаризации конфигурационного файла агента, на базе которой был выполнен сбор инвентаризационных данных.</td>
<td><br /></td></tr>
<tr>
<td>proc_file_name</td>
<td>string</td>
<td>Имя процесса, открывшего файловый объект (столбец COMMAND вывода lsof)</td>
<td><br /></td></tr>
<tr>
<td>proc_id</td>
<td>number</td>
<td>PID процесса, открывшего файловый объект (столбец PID вывода lsof)</td>
<td><br /></td></tr>
<tr>
<td>proc_e_usr_name</td>
<td>string</td>
<td>Эффективный пользователь процесса, открывшего файловый объект (столбец USER вывода lsof)</td>
<td><br /></td></tr>
<tr>
<td>file_path</td>
<td>string</td>
<td>Путь к открытому файловому объекту</td>
<td>/etc/file</td></tr>
<tr>
<td>file_*</td>
<td><a href="#FileFields" rel="nofollow">FileFields</a></td>
<td>Набор атрибутов файлового объекта, обнаруженного в процессе сбора данных, исключая информацию о принадлежности файлов к установленным пакетам (поля file_app_*) и расчёт хешей (поля file_md5, files_sha1 и file_sha256)</td>
<td><br /></td></tr>
<tr>
<td>file_yara_*</td>
<td><a href="#YaraFileFields" rel="nofollow">YaraFileFields</a></td>
<td><span style="color: rgb(23,43,77);">Набор полей, содержащих результаты yara-сканирования открытого файла. Добавляется только в том случае, если EDR-правило, на базе которого было сформировано соответствующее событие, вызывает yara-сканирование файлового объекта</span></td>
<td><span style="color: rgb(23,43,77);"><br /></span></td></tr></tbody></table>
<h1 class="auto-cursor-target">Инвентаризация автозагрузки</h1>
<p>Информация об объектах автозапуска, обнаруженном в процессе сбора данных.</p>
<p>event_type = AsepInfo</p>
<h2 class="auto-cursor-target">AsepInfo</h2>
<p>Агент поддерживает инвентаризацию следующих типов объектов автозапуска (признак типа объекта содержится в поле event_type_vendor):</p>
<ul>
<li>event_type_vendor = AutorunAtEntryFound - событие генерируется для каждой запланированной at-задачи.</li>
<li>event_type_vendor = AutorunBashEntryFound - событие генерируется для каждого блока команд из shell-скриптов .bashrc, .bash_profile, etc.</li>
<li>event_type_vendor = AutorunCronEntryFound - событие генерируется для каждой обнаруженной записи в системном или пользовательском crontab.&nbsp;</li>
<li>event_type_vendor = AutorunLdPreloadEntryFound - событие генерируется для каждой библиотеки, указанной в файле /etc/ld.so.preload</li>
<li>event_type_vendor = AutorunEnvironmentVariableFound - событие генерируется для каждого файла, обнаруженного в значении наблюдаемой переменной среды. Событие генерируется для следующих переменных окружения: LD_PRELOAD, LD_AUDIT, DT_RPATH, DT_RUNPATH. Дополнительные переменные окружения для наблюдения могут быть заданы в конфигурационном файле агента</li>
<li>event_type_vendor = AutorunKernelModuleFound - событие генерируется для каждого модуля ядра, добавленного в автозагрузку.</li>
<li>event_type_vendor = AutorunSystemdTimerFound - событие генерируется для каждого активного (enabled) systemd-таймера.</li>
<li>event_type_vendor = AutorunSystemdServiceFound - cобытие генерируется для каждого активного (enabled) systemd-сервиса.</li></ul>
<h3>Общие наборы полей событий инвентаризации автозагрузки</h3>
<h4>AsepFileFields</h4>
<p>Набор атрибутов файлового объекта, описывающего конфигурацию объекта автозапуска. Содержит атрибуты файлового объекта, из которого была получена информация об объекте автозапуска. Набор актуален для всех типов объектов автозапуска, кроме AutorunEnvironmentVariableFound.</p>
<ul>
<li>AutorunAtEntryFound - набор полей содержит атрибуты файла at-задачи</li>
<li>AutorunBashEntryFound - набор полей содержит атрибуты файла shell-скрипта</li>
<li>AutorunCronEntryFound - набор полей содержит атрибуты crontab-файла</li>
<li>AutorunLdPreloadEntryFound - набор полей содержит атрибуты файла /etc/<a href="http://ld.so">ld.so</a>.preload</li>
<li>AutorunKernelModuleFound - набор полей содержит атрибуты конфигурационного файла модуля ядра из каталога /etc/modules-load.d, /run/modules-load.d или /etc/sysconfig/modules</li>
<li>AutorunSystemdTimerFound - набор полей содержит атрибуты unit-файла systemd-сервиса</li>
<li>AutorunSystemdServiceFound - набор полей содержит атрибуты unit-файла systemd-таймера</li></ul>
<table class="fixed-width wrapped" style="width: 72.3908%;"><colgroup><col style="width: 18.9439%;" /><col style="width: 11.8189%;" /><col style="width: 47.5273%;" /><col style="width: 21.6262%;" /></colgroup>
<tbody>
<tr>
<th style="text-align: center;">
<p>Поле</p></th>
<th style="text-align: center;">
<p>Тип</p></th>
<th style="text-align: center;">
<p>Описание</p></th>
<th style="text-align: center;">
<p>Пример значения</p></th></tr>
<tr>
<td>asep_type</td>
<td><span style="color: rgb(23,43,77);">string</span></td>
<td>
<p><span style="color: rgb(23,43,77);">Тип автозапуска. Возможные значения:</span></p>
<ul>
<li><span style="color: rgb(23,43,77);">ATJob</span></li>
<li><span style="color: rgb(23,43,77);">Cron</span></li>
<li><span style="color: rgb(23,43,77);">SystemdService</span></li>
<li><span style="color: rgb(23,43,77);">SystemdTimer</span></li>
<li><span style="color: rgb(23,43,77);">LDPreload</span></li>
<li><span style="color: rgb(23,43,77);">EnvironmentVariable</span></li>
<li><span style="color: rgb(23,43,77);">KernelModule</span></li>
<li><span style="color: rgb(23,43,77);">BashScript</span></li></ul></td>
<td style="text-align: inherit;"><br /></td></tr>
<tr>
<td>asep_file_path</td>
<td><span style="color: rgb(23,43,77);">string</span></td>
<td><span style="color: rgb(23,43,77);">Абсолютный путь к файловому объекту, содержащему конфигурацию объекта автозапуска</span></td>
<td style="text-align: inherit;">/etc/contab</td></tr>
<tr>
<td>asep_file_size</td>
<td>number</td>
<td>Размер <span style="color: rgb(23,43,77);">файла</span></td>
<td>571</td></tr>
<tr>
<td>asep_file_type</td>
<td><span style="color: rgb(23,43,77);">string</span></td>
<td><span style="color: rgb(23,43,77);">Тип файлового объекта.</span> Возможные значения:
<ul style="text-align: left;">
<li><code>File</code>,</li>
<li><code>Directory</code>,&nbsp;</li>
<li><code>Link</code>,</li>
<li><code>Socket</code>,&nbsp;</li>
<li><code>Pipe</code>,</li>
<li><code>Block Device</code>,</li>
<li><code>Character Device</code>.</li></ul></td>
<td>File</td></tr>
<tr>
<td>asep_file_owner_id</td>
<td>number</td>
<td>Идентификатор пользователя-владельца файлового объекта</td>
<td>0</td></tr>
<tr>
<td>asep_file_owner_name</td>
<td>string</td>
<td>Имя пользователя-владельца файлового объекта</td>
<td>root</td></tr>
<tr>
<td>asep_file_group_id</td>
<td>number</td>
<td>Идентификатор группы файлового объекта</td>
<td>1010</td></tr>
<tr>
<td>asep_file_group_name</td>
<td>string</td>
<td>Имя группы файлового объекта</td>
<td>testuser</td></tr>
<tr>
<td>asep_file_ace_mask</td>
<td><span style="color: rgb(23,43,77);">string</span></td>
<td><span style="color: rgb(23,43,77);">Маска атрибутов файлового объекта в формате unix extended file mode (e.g. &quot;0100664&quot;).</span></td>
<td>0100600</td></tr>
<tr>
<td>asep_file_atime</td>
<td><span style="color: rgb(23,43,77);">string</span></td>
<td><span style="color: rgb(23,43,77);">Время последнего доступа к файловому объекту в формате<span>&nbsp;</span></span><code style="text-align: left;">ISO8601</code><span style="color: rgb(23,43,77);">.</span></td>
<td>2023-10-02T22:03:39.987</td></tr>
<tr>
<td>asep_file_mtime</td>
<td><span style="color: rgb(23,43,77);">string</span></td>
<td><span style="color: rgb(23,43,77);">Время последнего изменения файлового объекта в формате<span>&nbsp;</span></span><code style="text-align: left;">ISO8601</code><span style="color: rgb(23,43,77);">.</span></td>
<td>2023-10-02T12:39:50.500</td></tr>
<tr>
<td>asep_file_crtime</td>
<td>
<p style="text-align: left;"><span style="color: rgb(23,43,77);">string</span></p></td>
<td>
<p style="text-align: left;"><span style="color: rgb(23,43,77);">Время создания файлового объекта в формате<span>&nbsp;</span></span><code style="text-align: left;">ISO8601</code><span style="color: rgb(23,43,77);">. </span>Досутпно с Linux<span>&nbsp;</span><span style="color: rgb(48,48,48);text-decoration: none;">4.11+ (<a href="https://man7.org/linux/man-pages/man2/statx.2.html#VERSIONS" class="external-link">ref</a>).</span></p></td>
<td>2023-10-02T12:39:50.500</td></tr>
<tr>
<td>asep_file_age</td>
<td>number</td>
<td>Возраст <span style="color: rgb(23,43,77);">файлового объекта</span><span style="color: rgb(23,43,77);"> - количество секунд с момента создания файлового объекта до формирования события</span></td>
<td>9100</td></tr>
<tr>
<td>asep_file_mage</td>
<td><span style="color: rgb(23,43,77);">number</span></td>
<td><span style="color: rgb(23,43,77);">Количество секунд с момента последнего изменения файлового объекта, до формирования события</span></td>
<td>1200</td></tr>
<tr>
<td>asep_file_inode</td>
<td><span style="color: rgb(23,43,77);">number</span></td>
<td><span style="color: rgb(23,43,77);">Номер<span>&nbsp;</span></span><code style="text-align: left;">inode</code><span style="color: rgb(23,43,77);">, однозначно идентифицирующий данный объект файловой системы.</span></td>
<td>2129778</td></tr>
<tr>
<td>asep_file_inode_flags</td>
<td>
<p style="text-align: left;">string</p></td>
<td>
<p style="text-align: left;"><code>Inode</code>-флаги, присвоенные данному объекту файловой системы в формате аналогичном утилите<span>&nbsp;</span><code>lstattr</code>.</p>
<p style="text-align: left;">Подробнее см&nbsp;<code><a href="https://man7.org/linux/man-pages/man1/chattr.1.html#DESCRIPTION" class="external-link">$ man 7 chattr</a></code>.</p></td>
<td><span style="color: rgb(23,43,77);">-----------I--e-----</span></td></tr>
<tr>
<td>asep_file_nlink</td>
<td><span style="color: rgb(23,43,77);">number</span></td>
<td><span style="color: rgb(23,43,77);">Количество жестких ссылок (</span><em style="text-align: left;">hard links</em><span style="color: rgb(23,43,77);">) на данный файл (количество других объектов в системе с тем же значением<span>&nbsp;</span></span><code style="text-align: left;">inode</code><span style="color: rgb(23,43,77);">).</span></td>
<td>1</td></tr>
<tr>
<td>asep_file_tgt_path</td>
<td>
<p style="text-align: left;">string</p></td>
<td>
<p style="text-align: left;">Путь, на который указывает символическая ссылка. Заполняется только в случае, если файловый объект является символической ссылкой.</p></td>
<td>/etc/some/file</td></tr>
<tr>
<td>asep_file_tgt_ace_mask</td>
<td>
<p style="text-align: left;"><span style="color: rgb(23,43,77);text-decoration: none;">string</span></p></td>
<td>
<p style="text-align: left;"><span style="color: rgb(23,43,77);text-decoration: none;">Маска атрибутов файлового объекта</span>, на который указывает символическая ссылка,<span>&nbsp;</span><span style="color: rgb(23,43,77);text-decoration: none;">в формате unix extended file mode</span>.</p>
<p style="text-align: left;">Заполняется только в случае, если файловый объект является символической ссылкой.</p></td>
<td>0100600</td></tr>
<tr>
<td>asep_file_tgt_size</td>
<td><span style="color: rgb(23,43,77);">number</span></td>
<td><span style="color: rgb(23,43,77);">Размер файлового объекта, на который указывает символическая ссылка в байтах.</span></td>
<td>571</td></tr></tbody></table>
<h3>AutorunCronEntryFound - инвентаризация задач cron</h3>
<p>Cобытие генерируется для каждой обнаруженной записи в системном или пользовательском crontab.&nbsp;</p>
<p><a href="https://man7.org/linux/man-pages/man8/cron.8.html">https://man7.org/linux/man-pages/man8/cron.8.html</a></p>
<p>Парсер читает файлы (кроме .*) из списка ниже, на каждое отдельное задание из файла создает событие:</p>
<ul>
<li>/etc/crontab</li>
<li>/etc/cron.d/*</li>
<li>/var/spool/cron/* (RedHat, CentOS, etc.)</li>
<li>/var/spool/cron/crontabs/* (Debian, Ubuntu, etc.)</li></ul>
<p>Каждый crontab может содержать объявление переменных окружения. Если в crontab имеется переменная PATH, то она учитывается в поиске полного пути выполняемого файла из задания.</p>
<p>Так же на каждый файл (кроме .*) в директориях ниже создается отдельное событие:</p>
<ul>
<li>/etc/cron.daily/*</li>
<li>/etc/cron.hourly/*</li>
<li>/etc/cron.monthly/*</li>
<li>/etc/cron.weekly/*</li></ul>
<table class="fixed-width wrapped" style="width: 81.7961%;"><colgroup><col style="width: 13.5756%;" /><col style="width: 11.7211%;" /><col style="width: 37.0178%;" /><col style="width: 37.6113%;" /></colgroup>
<tbody>
<tr>
<th style="text-align: center;">
<p>Поле</p></th>
<th style="text-align: center;">
<p>Тип</p></th>
<th style="text-align: center;">
<p>Описание</p></th>
<th style="text-align: center;">
<p>Пример значения</p></th></tr>
<tr>
<td>
<p>event_id</p></td>
<td>number</td>
<td>
<p>262</p></td>
<td><br /></td></tr>
<tr>
<td>
<p>event_type</p></td>
<td><span style="color: rgb(23,43,77);text-decoration: none;"><span style="color: rgb(23,43,77);">string</span></span></td>
<td>AsepInfo</td>
<td><br /></td></tr>
<tr>
<td>
<p>event_type_vendor</p></td>
<td><span style="color: rgb(23,43,77);text-decoration: none;"><span style="color: rgb(23,43,77);">string</span></span></td>
<td>
<p>AutorunCronEntryFound</p></td>
<td><br /></td></tr>
<tr>
<td>
<p>event_*</p>
<p>rule_*</p></td>
<td><a href="#EventFields" rel="nofollow">EventFields</a></td>
<td>Набор полей, описывающих служебные атрибуты события</td>
<td><br /></td></tr>
<tr>
<td>dev_*</td>
<td><a href="#DeviceFields" rel="nofollow">DeviceFields</a></td>
<td>Набор полей, описывающих хост, с которого было получено событие.</td>
<td><br /></td></tr>
<tr>
<td>
<p>sensor_*</p>
<p>customer_*</p></td>
<td><a href="#SensorFields" rel="nofollow">SensorFields</a></td>
<td>Набор полей, описывающих агент, выполнивший генерацию события, и использованную конфигурацию.</td>
<td><br /></td></tr>
<tr>
<td>inventory_*</td>
<td><a href="#InventoryFields" rel="nofollow">InventoryFields</a></td>
<td>Набор полей, описывающих параметры группы инвентаризации конфигурационного файла агента, на базе которой был выполнен сбор инвентаризационных данных.</td>
<td><br /></td></tr>
<tr>
<td>asep_type</td>
<td>string</td>
<td>Cron</td>
<td><br /></td></tr>
<tr>
<td>asep_file_path</td>
<td>string</td>
<td>Путь к crontab-файлу</td>
<td><br /></td></tr>
<tr>
<td>asep_file_*</td>
<td><a href="#AsepFileFields" rel="nofollow">AsepFileFields</a></td>
<td>Набор атрибутов crontab-файла, из которого получена информация о задаче</td>
<td><br /></td></tr>
<tr>
<td>file_path</td>
<td>string</td>
<td>Путь к файлу, прописанного в автозапуск через задачу</td>
<td>/var/log/runme</td></tr>
<tr>
<td>file_exists</td>
<td>bool</td>
<td>Признак наличия файла, прописанного в автозапуск, в системе - true/false.</td>
<td>true</td></tr>
<tr>
<td>file_*</td>
<td><a href="#FileFields" rel="nofollow">FileFields</a></td>
<td>Набор атрибутов файла, прописанного в автозапуск через задачу - файл, путь к которому прописан в командной строке задачи в crontab-файла, или файл из каталога /etc/cron.daily, /etc/cron.hourly, /etc/cron.monthly или /etc/cron.weekly.</td>
<td><br /></td></tr>
<tr>
<td>file_yara_*</td>
<td><a href="#YaraFileFields" rel="nofollow">YaraFileFields</a></td>
<td><span style="color: rgb(23,43,77);">Набор полей, содержащих результаты yara-сканирования файла, прописанного в автозапуск. Добавляется только в том случае, если EDR-правило, на базе которого было сформировано соответствующее событие, вызывает yara-сканирование файлового объекта</span></td>
<td><span style="color: rgb(23,43,77);"><br /></span></td></tr>
<tr>
<td>file_dir_*</td>
<td>
<p><a href="#DirectoryFields" rel="nofollow">DirectoryFields</a></td>
<td>
<p>Набор атрибутов первой существующей директории, содержащей файл, прописанный в автозагрузку (путь к которому указан в file_path). &nbsp;</p>
<p>Например, для file_path = /tmp/dir/script.sh при условии, что /tmp/dir/script.sh и /tmp/dir не существуют, file_dir будет содержать путь /tmp. Все дальнейшие параметры &nbsp;file_dir_* будут описывать эту директорию.</p>
<p>Заполняется, только если file_exists = false.</p></td>
<td><br /></td></tr>
<tr>
<td>cmdline</td>
<td>
<p>string</p></td>
<td>
<p>Командная строка, прописанная в задачу.</p></td>
<td>/usr/lib64/sa/sa1 --boot</td></tr>
<tr>
<td>cmdline_fingerprint</td>
<td>
<p>string</p></td>
<td>
<p>Хэш AutorunEntryCommandLine, вычисляемый следующим образом:</p>
<p>все разделители токенов заменяются на ординарный пробел;<br />правила экранирования токенов командной строки приводятся к единому виду;<br />строка приводится к верхнему регистру;<br />от строки вычисляется MD5 хэш.</p></td>
<td>F80D471EA6FEB972988E504C84A86A68</td></tr>
<tr>
<td>asep_usr_name</td>
<td>string</td>
<td>Имя пользователя, от лица которого осуществляется запуск объекта.</td>
<td>user1</td></tr>
<tr>
<td>task_schedule</td>
<td>string</td>
<td>Расписание запуска объекта в формате cron schedule.</td>
<td>47 6 * * 7</td></tr></tbody></table>
<h3>AutorunAtEntryFound - инвентаризация At-задач</h3>
<p>Событие генерируется на каждую команду, прописанную на запуск в At-задачу. Если в одной At-задаче прописано несколько команд, то на каждую команду будет генерироваться отдельное событие.</p>
<p><a href="https://linux.die.net/man/1/at">https://linux.die.net/man/1/at</a></p>
<p>Парсер читает файлы (кроме .*) из директорий:</p>
<ul>
<li>/var/spool/cron/atjobs (Debian, Ubuntu, etc.)</li>
<li>/var/spool/at (RedHat, CentOS, etc.)</li></ul>
<p>Расписание - из имени файла, пользователь от которого выполняются задания - владелец файла.</p>
<p>At job файл есть shell скрипт, как правило в определенном формате, где последовательно задаются переменные окружения, меняется текущая директория и выполняется команда (команды) задания. Это позволяет извлечь PATH и cur dir для поиска полного пути выполнения. На каждый call expression соответственно генерируется события.</p>
<table class="fixed-width wrapped" style="width: 81.8568%;"><colgroup><col style="width: 13.5656%;" /><col style="width: 11.7866%;" /><col style="width: 36.9903%;" /><col style="width: 37.5834%;" /></colgroup>
<tbody>
<tr>
<th style="text-align: center;">
<p>Поле</p></th>
<th style="text-align: center;">
<p>Тип</p></th>
<th style="text-align: center;">
<p>Описание</p></th>
<th style="text-align: center;">
<p>Пример значения</p></th></tr>
<tr>
<td>
<p>event_id</p></td>
<td>number</td>
<td>
<p>260</p></td>
<td><br /></td></tr>
<tr>
<td>
<p>event_type</p></td>
<td><span style="color: rgb(23,43,77);text-decoration: none;"><span style="color: rgb(23,43,77);">string</span></span></td>
<td>AsepInfo</td>
<td><br /></td></tr>
<tr>
<td>
<p>event_type_vendor</p></td>
<td><span style="color: rgb(23,43,77);text-decoration: none;"><span style="color: rgb(23,43,77);">string</span></span></td>
<td>
<p>AutorunAtEntryFound</p></td>
<td><br /></td></tr>
<tr>
<td>
<p>event_*</p>
<p>rule_*</p></td>
<td><a href="#EventFields" rel="nofollow">EventFields</a></td>
<td>Набор полей, описывающих служебные атрибуты события</td>
<td><br /></td></tr>
<tr>
<td>dev_*</td>
<td><a href="#DeviceFields" rel="nofollow">DeviceFields</a></td>
<td>Набор полей, описывающих хост, с которого было получено событие.</td>
<td><br /></td></tr>
<tr>
<td>
<p>sensor_*</p>
<p>customer_*</p></td>
<td><a href="#SensorFields" rel="nofollow">SensorFields</a></td>
<td>Набор полей, описывающих агент, выполнивший генерацию события, и использованную конфигурацию.</td>
<td><br /></td></tr>
<tr>
<td>inventory_*</td>
<td><a href="#InventoryFields" rel="nofollow">InventoryFields</a></td>
<td>Набор полей, описывающих параметры группы инвентаризации конфигурационного файла агента, на базе которой был выполнен сбор инвентаризационных данных.</td>
<td><br /></td></tr>
<tr>
<td>asep_type</td>
<td>string</td>
<td>ATJob</td>
<td><br /></td></tr>
<tr>
<td>asep_file_path</td>
<td>string</td>
<td>Путь к At-файлу, из которого получена информация о задаче</td>
<td><br /></td></tr>
<tr>
<td>asep_file_*</td>
<td><a href="#AsepFileFields" rel="nofollow">AsepFileFields</a></td>
<td>Набор атрибутов At-файла, из которого получена информация о задаче</td>
<td><br /></td></tr>
<tr>
<td>file_path</td>
<td>string</td>
<td>Путь к файлу, прописанному в автозапуск</td>
<td>/var/tmp/a</td></tr>
<tr>
<td>file_exists</td>
<td>bool</td>
<td>Признак наличия файла, прописанного в автозапуск, в системе - true/false.</td>
<td>true</td></tr>
<tr>
<td>file_*</td>
<td><a href="#FileFields" rel="nofollow">FileFields</a></td>
<td>Набор атрибутов файла, прописанного в автозапуск через задачу - файл, путь к которому прописан в командной строке At-задачи</td>
<td><br /></td></tr>
<tr>
<td>file_yara_*</td>
<td><a href="#YaraFileFields" rel="nofollow">YaraFileFields</a></td>
<td><span style="color: rgb(23,43,77);">Набор полей, содержащих результаты yara-сканирования файла, прописанного в автозапуск. Добавляется только в том случае, если EDR-правило, на базе которого было сформировано соответствующее событие, вызывает yara-сканирование файлового объекта</span></td>
<td><span style="color: rgb(23,43,77);"><br /></span></td></tr>
<tr>
<td>file_dir_*</td>
<td>
<p><a href="#DirectoryFields" rel="nofollow">DirectoryFields</a></td>
<td>
<p>Набор атрибутов первой существующей директории, содержащей файл, прописанный в автозагрузку (путь к которому указан в file_path). &nbsp;</p>
<p>Например, для file_path = /tmp/dir/script.sh при условии, что /tmp/dir/script.sh и /tmp/dir не существуют, file_dir будет содержать путь /tmp. Все дальнейшие параметры &nbsp;file_dir_* будут описывать эту директорию.</p>
<p>Заполняется, только если file_exists = false.</p></td>
<td><br /></td></tr>
<tr>
<td>cmdline</td>
<td>
<p>string</p></td>
<td>
<p>Командная строка, прописанная в задачу.</p></td>
<td>/bin/bash &lt;&lt;'_END_OF_AT_JOB'\nping -c 4 <a href="http://ya.ru">ya.ru</a>\n\n_END_OF_AT_JOB</td></tr>
<tr>
<td>cmdline_fingerprint</td>
<td>
<p>string</p></td>
<td>
<p>Хэш AutorunEntryCommandLine, вычисляемый следующим образом:</p>
<ul>
<li>все разделители токенов заменяются на ординарный пробел;</li>
<li>правила экранирования токенов командной строки приводятся к единому виду;</li>
<li>строка приводится к верхнему регистру;</li>
<li>от строки вычисляется MD5 хэш.</li></ul></td>
<td>F80D471EA6FEB972988E504C84A86A68</td></tr>
<tr>
<td>asep_usr_name</td>
<td>string</td>
<td>Имя пользователя, от лица которого осуществляется запуск объекта.</td>
<td>user1</td></tr>
<tr>
<td>task_schedule</td>
<td>string</td>
<td>Время, на которое запланирован запуск объекта, в формате ISO8601.</td>
<td>2021-10-19T13:00:00.000</td></tr></tbody></table>
<h3>AutorunSystemdServiceFound - инвентаризация systemd-сервисов</h3>
<p>Событие генерируется для каждого активного (enabled) systemd-сервиса.</p>
<p>У системы запрашивается список зарегистрированных сервисов, их статус (systemctl list-unit-files), и список директорий расположения systemd юнитов (systemctl show --property UnitPath). Каждая директория сканируется на наличие юнитов (*.service, *.socket, *.timer) и сверяется статуc. Если юнит зарегистрирован в системе и имеет статус &quot;enabled&quot;, то генерируется события.</p>
<p>Если юнит не сервис (socket или timer) и имеет связанный (одноименный) юнит сервиса, то информация о командной строке запуска извлекается из одноименного юнита сервиса. Для юнита таймера создается событие с типом AutorunSystemdTimerFound, для остальных (сервисы и сокеты) AutorunSystemdServiceFound.</p>
<table class="fixed-width wrapped" style="width: 81.6141%;"><colgroup><col style="width: 13.606%;" /><col style="width: 11.5242%;" /><col style="width: 37.1003%;" /><col style="width: 37.6952%;" /></colgroup>
<tbody>
<tr>
<th style="text-align: center;">
<p>Поле</p></th>
<th style="text-align: center;">
<p>Тип</p></th>
<th style="text-align: center;">
<p>Описание</p></th>
<th style="text-align: center;">
<p>Пример значения</p></th></tr>
<tr>
<td>
<p>event_id</p></td>
<td>number</td>
<td>
<p>267</p></td>
<td><br /></td></tr>
<tr>
<td>
<p>event_type</p></td>
<td><span style="color: rgb(23,43,77);text-decoration: none;"><span style="color: rgb(23,43,77);">string</span></span></td>
<td>AsepInfo</td>
<td><br /></td></tr>
<tr>
<td>
<p>event_type_vendor</p></td>
<td><span style="color: rgb(23,43,77);text-decoration: none;"><span style="color: rgb(23,43,77);">string</span></span></td>
<td>
<p>AutorunSystemdServiceFound</p></td>
<td><br /></td></tr>
<tr>
<td>
<p>event_*</p>
<p>rule_*</p></td>
<td><a href="#EventFields" rel="nofollow">EventFields</a></td>
<td>Набор полей, описывающих служебные атрибуты события</td>
<td><br /></td></tr>
<tr>
<td>dev_*</td>
<td><a href="#DeviceFields" rel="nofollow">DeviceFields</a></td>
<td>Набор полей, описывающих хост, с которого было получено событие.</td>
<td><br /></td></tr>
<tr>
<td>
<p>sensor_*</p>
<p>customer_*</p></td>
<td><a href="#SensorFields" rel="nofollow">SensorFields</a></td>
<td>Набор полей, описывающих агент, выполнивший генерацию события, и использованную конфигурацию.</td>
<td><br /></td></tr>
<tr>
<td>inventory_*</td>
<td><a href="#InventoryFields" rel="nofollow">InventoryFields</a></td>
<td>Набор полей, описывающих параметры группы инвентаризации конфигурационного файла агента, на базе которой был выполнен сбор инвентаризационных данных.</td>
<td><br /></td></tr>
<tr>
<td>asep_type</td>
<td>string</td>
<td>SystemdService</td>
<td><br /></td></tr>
<tr>
<td>asep_file_path</td>
<td>string</td>
<td>Путь к unit-файлу systemd</td>
<td>/lib/systemd/system/cron.service</td></tr>
<tr>
<td>asep_file_*</td>
<td><a href="#AsepFileFields" rel="nofollow">AsepFileFields</a></td>
<td>Набор атрибутов unit-файла systemd, из которого получена информация о сервисе</td>
<td><br /></td></tr>
<tr>
<td>file_path</td>
<td>string</td>
<td>Путь к файлу, прописанного в автозапуск в качестве systemd-сервиса</td>
<td>/usr/sbin/cron</td></tr>
<tr>
<td>file_exists</td>
<td>bool</td>
<td>Признак наличия файла, прописанного в автозапуск, в системе - true/false.</td>
<td>true</td></tr>
<tr>
<td>file_*</td>
<td><a href="#FileFields" rel="nofollow">FileFields</a></td>
<td>Набор атрибутов файла, прописанного в автозапуск как systemd-сервис</td>
<td><br /></td></tr>
<tr>
<td>file_yara_*</td>
<td><a href="#YaraFileFields" rel="nofollow">YaraFileFields</a></td>
<td><span style="color: rgb(23,43,77);">Набор полей, содержащих результаты yara-сканирования файла, прописанного в автозапуск. Добавляется только в том случае, если EDR-правило, на базе которого было сформировано соответствующее событие, вызывает yara-сканирование файлового объекта</span></td>
<td><span style="color: rgb(23,43,77);"><br /></span></td></tr>
<tr>
<td>file_dir_*</td>
<td>
<p><a href="#DirectoryFields" rel="nofollow">DirectoryFields</a></td>
<td>
<p>Набор атрибутов первой существующей директории, содержащей файл, прописанный в автозагрузку (путь к которому указан в file_path). &nbsp;</p>
<p>Например, для file_path = /tmp/dir/script.sh при условии, что /tmp/dir/script.sh и /tmp/dir не существуют, file_dir будет содержать путь /tmp. Все дальнейшие параметры &nbsp;file_dir_* будут описывать эту директорию.</p>
<p>Заполняется, только если file_exists = false.</p></td>
<td><br /></td></tr>
<tr>
<td>cmdline</td>
<td>
<p>string</p></td>
<td>
<p>Командная строка, прописанная в сервис.</p></td>
<td>/bin/bash &lt;&lt;'_END_OF_AT_JOB'\nping -c 4 <a href="http://ya.ru">ya.ru</a>\n\n_END_OF_AT_JOB</td></tr>
<tr>
<td>cmdline_fingerprint</td>
<td>
<p>string</p></td>
<td>
<p>Хэш AutorunEntryCommandLine, вычисляемый следующим образом:</p>
<ul>
<li>все разделители токенов заменяются на ординарный пробел;</li>
<li>правила экранирования токенов командной строки приводятся к единому виду;</li>
<li>строка приводится к верхнему регистру;</li>
<li>от строки вычисляется MD5 хэш.</li></ul></td>
<td>F80D471EA6FEB972988E504C84A86A68</td></tr>
<tr>
<td>asep_usr_name</td>
<td>string</td>
<td>Имя пользователя, от лица которого осуществляется запуск объекта.</td>
<td>user1</td></tr>
<tr>
<td>asep_group_name</td>
<td>string</td>
<td>Группа пользователя, от лица которого осуществляется запуск объекта.</td>
<td>admin</td></tr>
<tr>
<td>asep_description</td>
<td>string</td>
<td>Описание systemd-юнита (содержимое поля Unit.Description).</td>
<td>Resets System Activity Logs</td></tr>
<tr>
<td>asep_isactive</td>
<td>bool</td>
<td>Запущен-ли описываемый systemd-сервис в момент инвентаризации.</td>
<td>true</td></tr></tbody></table>
<h3>AutorunSystemdTimerFound - инвентаризация systemd-таймеров</h3>
<p>Событие генерируется для каждого активного (enabled) systemd-таймера.</p>
<p>У системы запрашивается список зарегистрированных сервисов, их статус (systemctl list-unit-files), и список директорий расположения systemd юнитов (systemctl show --property UnitPath). Каждая директория сканируется на наличие юнитов таймеров (*.timer) и сверяется статуc. Если юнит зарегистрирован в системе и имеет статус &quot;enabled&quot;, то генерируется события.</p>
<p>Если юнит timer и имеет связанный (одноименный) юнит сервиса, то информация о командной строке запуска извлекается из одноименного юнита сервиса. Для юнита таймера создается событие с типом AutorunSystemdTimerFound, для остальных (сервисы и сокеты) AutorunSystemdServiceFound.</p>
<table class="fixed-width wrapped" style="width: 82.3422%;"><colgroup><col style="width: 13.4857%;" /><col style="width: 11.8644%;" /><col style="width: 36.4038%;" /><col style="width: 38.2461%;" /></colgroup>
<tbody>
<tr>
<th style="text-align: center;">
<p>Поле</p></th>
<th style="text-align: center;">
<p>Тип</p></th>
<th style="text-align: center;">
<p>Описание</p></th>
<th style="text-align: center;">
<p>Пример значения</p></th></tr>
<tr>
<td>
<p>event_id</p></td>
<td>number</td>
<td>
<p>266</p></td>
<td><br /></td></tr>
<tr>
<td>
<p>event_type</p></td>
<td><span style="color: rgb(23,43,77);text-decoration: none;"><span style="color: rgb(23,43,77);">string</span></span></td>
<td>AsepInfo</td>
<td><br /></td></tr>
<tr>
<td>
<p>event_type_vendor</p></td>
<td><span style="color: rgb(23,43,77);text-decoration: none;"><span style="color: rgb(23,43,77);">string</span></span></td>
<td>
<p>AutorunSystemdTimerFound</p></td>
<td><br /></td></tr>
<tr>
<td>
<p>event_*</p>
<p>rule_*</p></td>
<td><a href="#EventFields" rel="nofollow">EventFields</a></td>
<td>Набор полей, описывающих служебные атрибуты события</td>
<td><br /></td></tr>
<tr>
<td>dev_*</td>
<td><a href="#DeviceFields" rel="nofollow">DeviceFields</a></td>
<td>Набор полей, описывающих хост, с которого было получено событие.</td>
<td><br /></td></tr>
<tr>
<td>
<p>sensor_*</p>
<p>customer_*</p></td>
<td><a href="#SensorFields" rel="nofollow">SensorFields</a></td>
<td>Набор полей, описывающих агент, выполнивший генерацию события, и использованную конфигурацию.</td>
<td><br /></td></tr>
<tr>
<td>inventory_*</td>
<td><a href="#InventoryFields" rel="nofollow">InventoryFields</a></td>
<td>Набор полей, описывающих параметры группы инвентаризации конфигурационного файла агента, на базе которой был выполнен сбор инвентаризационных данных.</td>
<td><br /></td></tr>
<tr>
<td>asep_type</td>
<td>string</td>
<td>SystemdTimer</td>
<td><br /></td></tr>
<tr>
<td>asep_file_path</td>
<td>string</td>
<td>Путь к unit-файлу systemd</td>
<td>/usr/lib/systemd/system/unbound-anchor.timer</td></tr>
<tr>
<td>asep_file_*</td>
<td><a href="#AsepFileFields" rel="nofollow">AsepFileFields</a></td>
<td>Набор атрибутов unit-файла systemd, из которого получена информация о таймере</td>
<td><br /></td></tr>
<tr>
<td>file_path</td>
<td>string</td>
<td>Путь к файлу, прописанному в автозапуск как systemd-сервис, связный с таймером</td>
<td>/usr/sbin/unbound-anchor</td></tr>
<tr>
<td>file_exists</td>
<td>bool</td>
<td>Признак наличия файла, прописанного в автозапуск, в системе - true/false.</td>
<td>true</td></tr>
<tr>
<td>file_*</td>
<td><a href="#FileFields" rel="nofollow">FileFields</a></td>
<td>Набор атрибутов файла, прописанного в автозапуск как systemd-сервис, связный с таймером</td>
<td><br /></td></tr>
<tr>
<td>file_yara_*</td>
<td><a href="#YaraFileFields" rel="nofollow">YaraFileFields</a></td>
<td><span style="color: rgb(23,43,77);">Набор полей, содержащих результаты yara-сканирования файла, прописанного в автозапуск. Добавляется только в том случае, если EDR-правило, на базе которого было сформировано соответствующее событие, вызывает yara-сканирование файлового объекта</span></td>
<td><span style="color: rgb(23,43,77);"><br /></span></td></tr>
<tr>
<td>file_dir_*</td>
<td>
<p><a href="#DirectoryFields" rel="nofollow">DirectoryFields</a></td>
<td>
<p>Набор атрибутов первой существующей директории, содержащей файл, прописанный в автозагрузку (путь к которому указан в file_path). &nbsp;</p>
<p>Например, для file_path = /tmp/dir/script.sh при условии, что /tmp/dir/script.sh и /tmp/dir не существуют, file_dir будет содержать путь /tmp. Все дальнейшие параметры &nbsp;file_dir_* будут описывать эту директорию.</p>
<p>Заполняется, только если file_exists = false.</p></td>
<td><br /></td></tr>
<tr>
<td>cmdline</td>
<td>
<p>string</p></td>
<td>
<p>Командная строка, прописанная в связный с таймером systemd-сервис.</p></td>
<td>/bin/bash &lt;&lt;'_END_OF_AT_JOB'\nping -c 4 <a href="http://ya.ru">ya.ru</a>\n\n_END_OF_AT_JOB</td></tr>
<tr>
<td>cmdline_fingerprint</td>
<td>
<p>string</p></td>
<td>
<p>Хэш AutorunEntryCommandLine, вычисляемый следующим образом:</p>
<ul>
<li>все разделители токенов заменяются на ординарный пробел;</li>
<li>правила экранирования токенов командной строки приводятся к единому виду;</li>
<li>строка приводится к верхнему регистру;</li>
<li>от строки вычисляется MD5 хэш.</li></ul></td>
<td>F80D471EA6FEB972988E504C84A86A68</td></tr>
<tr>
<td>asep_usr_name</td>
<td>string</td>
<td>Имя пользователя, от лица которого осуществляется запуск объекта.</td>
<td>user1</td></tr>
<tr>
<td>asep_group_name</td>
<td>string</td>
<td>Группа пользователя, от лица которого осуществляется запуск объекта.</td>
<td>admin</td></tr>
<tr>
<td>asep_description</td>
<td>string</td>
<td>Описание systemd-юнита (содержимое поля Unit.Description).</td>
<td>Resets System Activity Logs</td></tr>
<tr>
<td>asep_isactive</td>
<td>bool</td>
<td>Активен-ли (запланирован-ли) описываемый systemd-таймер в момент инвентаризации.</td>
<td>false</td></tr>
<tr>
<td>task_schedule</td>
<td>string</td>
<td>Расписание запуска объекта в формате systemd.timer.</td>
<td>OnBootSec=1min\nOnUnitActiveSec=1min\nUnit=my-timer.service</td></tr></tbody></table>
<h3>AutorunKernelModuleFound - инвентаризация модулей ядра</h3>
<p>Событие генерируется для каждого модуля ядра, добавленного в автозагрузку.</p>
<p>Создается кэш информации о загружаемых модулях ядра по списку из файла /lib/modules/`uname -r`/modules.dep, сама информация извлекается из секции .modinfo каждого файла модуля.</p>
<p>Сканируются директории:</p>
<ul>
<li>/etc/modules-load.d/*.conf</li>
<li>/run/modules-load.d/*.conf</li>
<li>/usr/lib/modules-load.d/*.conf</li></ul>
<p>Из полученных файлов извлекаются имена модулей, по информации из кэша по этим модулям формируются события.</p>
<table class="fixed-width wrapped" style="width: 80.5825%;"><colgroup><col style="width: 13.9307%;" /><col style="width: 11.5211%;" /><col style="width: 37.7259%;" /><col style="width: 36.747%;" /></colgroup>
<tbody>
<tr>
<th style="text-align: center;">
<p>Поле</p></th>
<th style="text-align: center;">
<p>Тип</p></th>
<th style="text-align: center;">
<p>Описание</p></th>
<th style="text-align: center;">
<p>Пример значения</p></th></tr>
<tr>
<td>
<p>event_id</p></td>
<td>number</td>
<td>
<p>265</p></td>
<td><br /></td></tr>
<tr>
<td>
<p>event_type</p></td>
<td><span style="color: rgb(23,43,77);text-decoration: none;"><span style="color: rgb(23,43,77);">string</span></span></td>
<td>AsepInfo</td>
<td><br /></td></tr>
<tr>
<td>
<p>event_type_vendor</p></td>
<td><span style="color: rgb(23,43,77);text-decoration: none;"><span style="color: rgb(23,43,77);">string</span></span></td>
<td>
<p>AutorunKernelModuleFound</p></td>
<td><br /></td></tr>
<tr>
<td>
<p>event_*</p>
<p>rule_*</p></td>
<td><a href="#EventFields" rel="nofollow">EventFields</a></td>
<td>Набор полей, описывающих служебные атрибуты события</td>
<td><br /></td></tr>
<tr>
<td>dev_*</td>
<td><a href="#DeviceFields" rel="nofollow">DeviceFields</a></td>
<td>Набор полей, описывающих хост, с которого было получено событие.</td>
<td><br /></td></tr>
<tr>
<td>
<p>sensor_*</p>
<p>customer_*</p></td>
<td><a href="#SensorFields" rel="nofollow">SensorFields</a></td>
<td>Набор полей, описывающих агент, выполнивший генерацию события, и использованную конфигурацию.</td>
<td><br /></td></tr>
<tr>
<td>inventory_*</td>
<td><a href="#InventoryFields" rel="nofollow">InventoryFields</a></td>
<td>Набор полей, описывающих параметры группы инвентаризации конфигурационного файла агента, на базе которой был выполнен сбор инвентаризационных данных.</td>
<td><br /></td></tr>
<tr>
<td>asep_type</td>
<td>string</td>
<td>KernelModule</td>
<td><br /></td></tr>
<tr>
<td>asep_file_path</td>
<td>string</td>
<td>Путь к конфигурационному файлу модуля ядра</td>
<td>/etc/modules-load.d/8021q.conf</td></tr>
<tr>
<td>asep_file_*</td>
<td>
<p><a href="#AsepFileFields" rel="nofollow">AsepFileFields</a></p></td>
<td>
<p>Набор атрибутов конфигурационного файла модуля ядра, из которого получена информация о модуле</p>
<p>Сканируются следующий директории в рамках инвентаризации модулей ядра:</p>
<ul>
<li>/etc/modules-load.d/*.conf</li>
<li>/run/modules-load.d/*.conf</li>
<li>/usr/lib/modules-load.d/*.conf</li></ul></td>
<td><br /></td></tr>
<tr>
<td>file_path</td>
<td>string</td>
<td>Путь к файлу модуля ядра</td>
<td>/lib/modules/4.18.0-348.7.1.el8_5.x86_64/kernel/net/8021q/8021q.ko.xz</td></tr>
<tr>
<td>file_exists</td>
<td>bool</td>
<td>Признак наличия файла модуля ядра в системе - true/false.</td>
<td>true</td></tr>
<tr>
<td>file_*</td>
<td><a href="#FileFields" rel="nofollow">FileFields</a></td>
<td>Набор атрибутов файла модуля ядра</td>
<td><br /></td></tr>
<tr>
<td>file_yara_*</td>
<td><a href="#YaraFileFields" rel="nofollow">YaraFileFields</a></td>
<td><span style="color: rgb(23,43,77);">Набор полей, содержащих результаты yara-сканирования файла, прописанного в автозапуск. Добавляется только в том случае, если EDR-правило, на базе которого было сформировано соответствующее событие, вызывает yara-сканирование файлового объекта</span></td>
<td><span style="color: rgb(23,43,77);"><br /></span></td></tr>
<tr>
<td>file_dir_*</td>
<td>
<p><a href="#DirectoryFields" rel="nofollow">DirectoryFields</a></td>
<td>
<p>Набор атрибутов первой существующей директории, содержащей файл, прописанный в автозагрузку (путь к которому указан в file_path). &nbsp;</p>
<p>Например, для file_path = /tmp/dir/script.sh при условии, что /tmp/dir/script.sh и /tmp/dir не существуют, file_dir будет содержать путь /tmp. Все дальнейшие параметры &nbsp;file_dir_* будут описывать эту директорию.</p>
<p>Заполняется, только если file_exists = false.</p></td>
<td><br /></td></tr>
<tr>
<td>file_version</td>
<td>string</td>
<td>Версия файла. Поле version структуры .modinfo ELF-файла.</td>
<td>0.1fixed</td></tr>
<tr>
<td>file_description</td>
<td>string</td>
<td>Описание файла. Поле description структуры .modinfo ELF-файла.</td>
<td>Library for Intel SpeedStep 1 or 2 cpufreq drivers.</td></tr>
<tr>
<td>file_companyname</td>
<td>string</td>
<td>Автор файла. Поле author структуры .modinfo ELF-файла.</td>
<td>Dominik Brodowski &lt;linux@<a href="http://brodo.de">brodo.de</a>&gt;</td></tr>
<tr>
<td>file_sig</td>
<td>string</td>
<td>Владелец подписи. Поле signer структуры .modinfo ELF-файла.</td>
<td>TestName</td></tr>
<tr>
<td>file_sig_key_id</td>
<td>string</td>
<td>ID ключа подписи. Поле sig_key структуры .modinfo ELF-файла либо ID публичного ключа из &quot;присоединённой&quot; подписи.</td>
<td>F9:00:09:CE:B1:E1:41:07</td></tr>
<tr>
<td>asep_isactive</td>
<td>bool</td>
<td>Признак того, что модуль загружен в ядро в момент сбора информации.</td>
<td>false</td></tr></tbody></table>
<h3>AutorunLdPreloadEntryFound - инвентаризация ld.so.preload,</h3>
<p>Событие генерируется для каждой библиотеки, указанной в файле /etc/ld.so.preload.</p>
<ul>
<li><a href="https://man7.org/linux/man-pages/man8/ld.so.8.html">https://man7.org/linux/man-pages/man8/ld.so.8.html</a></li></ul>
<p>Читается файл /etc/<a href="http://ld.so">ld.so</a>.preload. На каждую библиотеку, указанную в этих источниках, генерируется событие.</p>
<table class="fixed-width wrapped" style="width: 80.8859%;"><colgroup><col style="width: 13.2783%;" /><col style="width: 12.8282%;" /><col style="width: 37.9595%;" /><col style="width: 35.9339%;" /></colgroup>
<tbody>
<tr>
<th style="text-align: center;">
<p>Поле</p></th>
<th style="text-align: center;">
<p>Тип</p></th>
<th style="text-align: center;">
<p>Описание</p></th>
<th style="text-align: center;">
<p>Пример значения</p></th></tr>
<tr>
<td>
<p>event_id</p></td>
<td>number</td>
<td>
<p>263</p></td>
<td><br /></td></tr>
<tr>
<td>
<p>event_type</p></td>
<td><span style="color: rgb(23,43,77);text-decoration: none;"><span style="color: rgb(23,43,77);">string</span></span></td>
<td>AsepInfo</td>
<td><br /></td></tr>
<tr>
<td>
<p>event_type_vendor</p></td>
<td><span style="color: rgb(23,43,77);text-decoration: none;"><span style="color: rgb(23,43,77);">string</span></span></td>
<td>
<p>AutorunLdPreloadEntryFound</p></td>
<td><br /></td></tr>
<tr>
<td>
<p>event_*</p>
<p>rule_*</p></td>
<td><a href="#EventFields" rel="nofollow">EventFields</a></td>
<td>Набор полей, описывающих служебные атрибуты события</td>
<td><br /></td></tr>
<tr>
<td>dev_*</td>
<td><a href="#DeviceFields" rel="nofollow">DeviceFields</a></td>
<td>Набор полей, описывающих хост, с которого было получено событие.</td>
<td><br /></td></tr>
<tr>
<td>
<p>sensor_*</p>
<p>customer_*</p></td>
<td><a href="#SensorFields" rel="nofollow">SensorFields</a></td>
<td>Набор полей, описывающих агент, выполнивший генерацию события, и использованную конфигурацию.</td>
<td><br /></td></tr>
<tr>
<td>inventory_*</td>
<td><a href="#InventoryFields" rel="nofollow">InventoryFields</a></td>
<td>Набор полей, описывающих параметры группы инвентаризации конфигурационного файла агента, на базе которой был выполнен сбор инвентаризационных данных.</td>
<td><br /></td></tr>
<tr>
<td>asep_file_*</td>
<td>
<p><a href="#AsepFileFields" rel="nofollow">AsepFileFields</a></p></td>
<td>
<p>Набор атрибутов файла /etc/ld.so.preload</p></td>
<td><br /></td></tr>
<tr>
<td>asep_type</td>
<td>string</td>
<td>LDPreload</td>
<td><br /></td></tr>
<tr>
<td>file_path</td>
<td>string</td>
<td>Путь к библиотеке</td>
<td>/home/a.so</td></tr>
<tr>
<td>file_exists</td>
<td>bool</td>
<td>Признак наличия файла библиотеки в системе - true/false.</td>
<td>true</td></tr>
<tr>
<td>file_*</td>
<td><a href="#FileFields" rel="nofollow">FileFields</a></td>
<td>Набор атрибутов библиотеки</td>
<td><br /></td></tr>
<tr>
<td>file_yara_*</td>
<td><a href="#YaraFileFields" rel="nofollow">YaraFileFields</a></td>
<td><span style="color: rgb(23,43,77);">Набор полей, содержащих результаты yara-сканирования файла, прописанного в автозапуск. Добавляется только в том случае, если EDR-правило, на базе которого было сформировано соответствующее событие, вызывает yara-сканирование файлового объекта</span></td>
<td><span style="color: rgb(23,43,77);"><br /></span></td></tr>
<tr>
<td>file_dir_*</td>
<td>
<p><a href="#DirectoryFields" rel="nofollow">DirectoryFields</a></td>
<td>
<p>Набор атрибутов первой существующей директории, содержащей файл, прописанный в автозагрузку (путь к которому указан в file_path). &nbsp;</p>
<p>Например, для file_path = /tmp/dir/script.sh при условии, что /tmp/dir/script.sh и /tmp/dir не существуют, file_dir будет содержать путь /tmp. Все дальнейшие параметры &nbsp;file_dir_* будут описывать эту директорию.</p>
<p>Заполняется, только если file_exists = false.</p></td>
<td><br /></td></tr></tbody></table>
<h3>AutorunEnvironmentVariableFound - инвентаризация переменных окружения</h3>
<p>Событие генерируется для каждого файла, обнаруженного в значении наблюдаемой переменной среды.</p>
<table class="fixed-width wrapped" style="width: 80.8859%;"><colgroup><col style="width: 13.5033%;" /><col style="width: 12.6032%;" /><col style="width: 37.7344%;" /><col style="width: 36.084%;" /></colgroup>
<tbody>
<tr>
<th style="text-align: center;">
<p>Поле</p></th>
<th style="text-align: center;">
<p>Тип</p></th>
<th style="text-align: center;">
<p>Описание</p></th>
<th style="text-align: center;">
<p>Пример значения</p></th></tr>
<tr>
<td>
<p>event_id</p></td>
<td>number</td>
<td>
<p>264</p></td>
<td><br /></td></tr>
<tr>
<td>
<p>event_type</p></td>
<td><span style="color: rgb(23,43,77);text-decoration: none;"><span style="color: rgb(23,43,77);">string</span></span></td>
<td>AsepInfo</td>
<td><br /></td></tr>
<tr>
<td>
<p>event_type_vendor</p></td>
<td><span style="color: rgb(23,43,77);text-decoration: none;"><span style="color: rgb(23,43,77);">string</span></span></td>
<td>
<p>AutorunEnvironmentVariableFound</p></td>
<td><br /></td></tr>
<tr>
<td>
<p>event_*</p>
<p>rule_*</p></td>
<td><a href="#EventFields" rel="nofollow">EventFields</a></td>
<td>Набор полей, описывающих служебные атрибуты события</td>
<td><br /></td></tr>
<tr>
<td>dev_*</td>
<td><a href="#DeviceFields" rel="nofollow">DeviceFields</a></td>
<td>Набор полей, описывающих хост, с которого было получено событие.</td>
<td><br /></td></tr>
<tr>
<td>
<p>sensor_*</p>
<p>customer_*</p></td>
<td><a href="#SensorFields" rel="nofollow">SensorFields</a></td>
<td>Набор полей, описывающих агент, выполнивший генерацию события, и использованную конфигурацию.</td>
<td><br /></td></tr>
<tr>
<td>inventory_*</td>
<td><a href="#InventoryFields" rel="nofollow">InventoryFields</a></td>
<td>Набор полей, описывающих параметры группы инвентаризации конфигурационного файла агента, на базе которой был выполнен сбор инвентаризационных данных.</td>
<td><br /></td></tr>
<tr>
<td>asep_type</td>
<td>string</td>
<td>EnvironmentVariable</td>
<td><br /></td></tr>
<tr>
<td>asep_file_path</td>
<td>string</td>
<td>
<p>Имя наблюдаемой переменной окружения. Событие генерируется для следующих переменных окружения:</p>
<ul>
<li>LD_PRELOAD</li>
<li>LD_AUDIT</li>
<li>DT_RPATH</li>
<li>DT_RUNPATH.</li></ul>
<p>Дополнительные переменные окружения для наблюдения могут быть заданы в конфигурационном файле агента</p></td>
<td>LD_PRELOAD</td></tr>
<tr>
<td>file_path</td>
<td>string</td>
<td>Путь к файлу, прописанный в переменной окружения</td>
<td>/usr/somefile</td></tr>
<tr>
<td>file_exists</td>
<td>bool</td>
<td>Признак наличия в системе файла, путь к которому (значение поля file_path) прописан в наблюдаемой переменной окружения&nbsp;</td>
<td>true</td></tr>
<tr>
<td>file_*</td>
<td><a href="#FileFields" rel="nofollow">FileFields</a></td>
<td>Набор атрибутов файла, путь к которому прописан в наблюдаемой переменной окружения</td>
<td><br /></td></tr>
<tr>
<td>file_yara_*</td>
<td><a href="#YaraFileFields" rel="nofollow">YaraFileFields</a></td>
<td><span style="color: rgb(23,43,77);">Набор полей, содержащих результаты yara-сканирования файла, прописанного в автозапуск. Добавляется только в том случае, если EDR-правило, на базе которого было сформировано соответствующее событие, вызывает yara-сканирование файлового объекта</span></td>
<td><span style="color: rgb(23,43,77);"><br /></span></td></tr>
<tr>
<td>file_dir_*</td>
<td>
<p><a href="#DirectoryFields" rel="nofollow">DirectoryFields</a></td>
<td>
<p>Набор атрибутов первой существующей директории, содержащей файл, прописанный в автозагрузку (путь к которому указан в file_path). &nbsp;</p>
<p>Например, для file_path = /tmp/dir/script.sh при условии, что /tmp/dir/script.sh и /tmp/dir не существуют, file_dir будет содержать путь /tmp. Все дальнейшие параметры &nbsp;file_dir_* будут описывать эту директорию.</p>
<p>Заполняется, только если file_exists = false.</p></td>
<td><br /></td></tr></tbody></table>
<h3>AutorunBashEntryFound - инвентаризация команд из shell-скрипотов</h3>
<p>Cобытие генерируется для каждого блока команд из shell-скриптов .bashrc, .bash_profile, etc.</p>
<table class="fixed-width wrapped" style="width: 81.1286%;"><colgroup><col style="width: 13.4629%;" /><col style="width: 12.8647%;" /><col style="width: 37.6215%;" /><col style="width: 35.9761%;" /></colgroup>
<tbody>
<tr>
<th style="text-align: center;">
<p>Поле</p></th>
<th style="text-align: center;">
<p>Тип</p></th>
<th style="text-align: center;">
<p>Описание</p></th>
<th style="text-align: center;">
<p>Пример значения</p></th></tr>
<tr>
<td>
<p>event_id</p></td>
<td>number</td>
<td>
<p>261</p></td>
<td><br /></td></tr>
<tr>
<td>
<p>event_type</p></td>
<td><span style="color: rgb(23,43,77);text-decoration: none;"><span style="color: rgb(23,43,77);">string</span></span></td>
<td>AsepInfo</td>
<td><br /></td></tr>
<tr>
<td>
<p>event_type_vendor</p></td>
<td><span style="color: rgb(23,43,77);text-decoration: none;"><span style="color: rgb(23,43,77);">string</span></span></td>
<td>
<p>AutorunBashEntryFound</p></td>
<td><br /></td></tr>
<tr>
<td>
<p>event_*</p>
<p>rule_*</p></td>
<td><a href="#EventFields" rel="nofollow">EventFields</a></td>
<td>Набор полей, описывающих служебные атрибуты события</td>
<td><br /></td></tr>
<tr>
<td>dev_*</td>
<td><a href="#DeviceFields" rel="nofollow">DeviceFields</a></td>
<td>Набор полей, описывающих хост, с которого было получено событие.</td>
<td><br /></td></tr>
<tr>
<td>
<p>sensor_*</p>
<p>customer_*</p></td>
<td><a href="#SensorFields" rel="nofollow">SensorFields</a></td>
<td>Набор полей, описывающих агент, выполнивший генерацию события, и использованную конфигурацию.</td>
<td><br /></td></tr>
<tr>
<td>inventory_*</td>
<td><a href="#InventoryFields" rel="nofollow">InventoryFields</a></td>
<td>Набор полей, описывающих параметры группы инвентаризации конфигурационного файла агента, на базе которой был выполнен сбор инвентаризационных данных.</td>
<td><br /></td></tr>
<tr>
<td>asep_type</td>
<td>string</td>
<td>BashScript</td>
<td><br /></td></tr>
<tr>
<td>asep_file_path</td>
<td>string</td>
<td>Путь к файлу shell-скрипта</td>
<td><br /></td></tr>
<tr>
<td>asep_file_*</td>
<td><a href="#AsepFileFields" rel="nofollow">AsepFileFields</a></td>
<td>Набор атрибутов файла shell-скрипта</td>
<td><br /></td></tr>
<tr>
<td>file_path</td>
<td>string</td>
<td>&nbsp;Путь к файлу, запуск которого прописан в shell-скрипте</td>
<td><br /></td></tr>
<tr>
<td>file_exists</td>
<td>bool</td>
<td>Признак наличия в системе файла по пути file_path</td>
<td>true</td></tr>
<tr>
<td>file_*</td>
<td><a href="#FileFields" rel="nofollow">FileFields</a></td>
<td>Набор атрибутов файла, запуск которого прописан в shell-скрипте</td>
<td><br /></td></tr>
<tr>
<td>file_yara_*</td>
<td><a href="#YaraFileFields" rel="nofollow">YaraFileFields</a></td>
<td><span style="color: rgb(23,43,77);">Набор полей, содержащих результаты yara-сканирования файла, прописанного в автозапуск. Добавляется только в том случае, если EDR-правило, на базе которого было сформировано соответствующее событие, вызывает yara-сканирование файлового объекта</span></td>
<td><span style="color: rgb(23,43,77);"><br /></span></td></tr>
<tr>
<td>file_dir_*</td>
<td>
<p><a href="#DirectoryFields" rel="nofollow">DirectoryFields</a></td>
<td>
<p><ac:link ac:anchor="Набор атрибутов директории файлового объекта"><ac:plain-text-link-body><![CDATA[Набор атрибутов первой существующей директории, содержащей файл, прописанный в автозагрузку (путь к которому указан в file_path)]]></ac:plain-text-link-body></ac:link>. &nbsp;</p>
<p>Например, для file_path = /tmp/dir/script.sh при условии, что /tmp/dir/script.sh и /tmp/dir не существуют, file_dir будет содержать путь /tmp. Все дальнейшие параметры &nbsp;file_dir_* будут описывать эту директорию.</p>
<p>Заполняется, только если file_exists = false.</p></td>
<td><br /></td></tr>
<tr>
<td>asep_usr_name</td>
<td>string</td>
<td>Имя пользователя, от лица которого осуществляется запуск объекта.</td>
<td>root</td></tr></tbody></table>
<p class="auto-cursor-target"><br /></p>