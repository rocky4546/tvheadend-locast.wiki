#### I see a log message "Unable to load xxx module"?

These are associated with optional modules that provide additional functionality. As in example, the cryptography module is used to encrypt passwords in the config.ini file.  By default, passwords are in the clear.  If you want encryption, then install the module, restart the service and enable use_encryption.