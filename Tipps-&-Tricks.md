

## ------------- Notizen vom 29.11.2017

### Thomas Blum 
@tbaddade

> Unsere Projekte liegen auf github, entwickelt wird lokal und vie console wird dann alles auf den test, stage oder liveserver gespielt. Wir deployen via ydeploy was wieder deployer verwendet. Das build wird lokal erstellt und dann auf den Server gespielt. Die DB Struktur und Teile der Daten wird  synchron gehalten.
> Damit auch die Server unterschieden werden und vor allem auf dem Liveserver nicht ausversehen was anlegt, was nicht angelegt werden darf, kann man sich diese CSS Dateien laden
https://github.com/yakamara/yakme/tree/master/assets/css

und diesen Part in sein AddOn packen
https://github.com/yakamara/yakme/blob/master/boot.php#L46-L68


***

### Marco Hanke 
@MarcoHanke

Ich hab das mit den Labels von Elricco modifiziert, der macht das ähnlich wie Thomas. Ich lasse mir immer noch die DB mit im Label ausgeben. 

`<?php`

    `rex_extension::register('OUTPUT_FILTER',function(rex_extension_point $ep){`

    `$suchmuster = '<div id="rex-start-of-page" class="rex-page">';`



    `$configFile = rex_path::coreData('config.yml');`

    `$config = rex_file::getConfig($configFile);`

    `$db = $config['db'][1]['name'];`

    `if (isset($config['servername'])) {`

        `$server = $config['servername'];`

    `} else {`

        `$server = 'Server';`

    `}`



    `if (isset($config['env']) && $config['env'] == 'development') {`

    `$env = ' Entwicklungsumgebung';`

    `$color = '#3bb594';`

    `}`



    `else if (isset($config['env']) && $config['env'] == 'staging') {`

    `$env =' Stagingserver';`

    `$color = '#c57214';`

    `}`



    `else if (isset($config['env']) && $config['env'] == 'production') {`

    `$env =' Liveserver !!!';`

    `$color = '#940e00';`

    `}`





    `$output = '<div style="position: fixed !important; z-index: 1000 !important; background-color:'.$color.'; font-size: 12px; font-weight: bolder; color: #fff; text-align: center; padding: 4px; left: 50%; width: 400px; margin-left: -200px; border-radius: 0 0 5px 5px; box-shadow: #000 0px 0px 5px;">'.$server.' ('.$db.')<br>'.$env.'</div><div id="rex-start-of-page" class="rex-page">';`





    `$ep->setSubject(str_replace($suchmuster, $output, $ep->getSubject()));`

`});`


