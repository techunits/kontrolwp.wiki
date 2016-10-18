## kwp_get_setting()

### Description:
This method can be used to fetch option settings saved to database by KontrolWP plugin to the table wp_options.

### Usage:
<?php $value = kwp_get_setting('somekey'); ?>

### Compatibility:
This method is available on **KontrolWP - 2.0.2** or greater.


***

## kwp_the_setting()

### Description:
This method can be used to print option settings saved to database by KontrolWP plugin to the table wp_options.
Only difference this method has with "kwp_get_setting()", this will directly echo the output.

### Usage:
<?php kwp_the_setting('somekey'); ?>

### Compatibility:
This method is available on **KontrolWP - 2.0.2** or greater.

