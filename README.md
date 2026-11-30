# mediawiki-extensions-Ainut

Ainut is a MediaWiki extension for applications and reviews for Aineeton kulttuuriperintö.

**Maintenance ended on November 30, 2026. Version 1.2.0 is the final version.**

How to edit applications manually:

```php
$mng = new Ainut\ApplicationManager( wfGetLB() );
$app = $mng->findLatestByUser( User::newFromName( 'Risblo' )->getId() );
$fields = $app->getFields();
var_dump( $fields );
$app->setFields( $fields );
$app->setRevision( $app->getRevision() + 1 );
$app->setTimestamp( 0 );
$mng->saveApplication( $app );
```
