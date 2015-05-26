## nginx

 * Default: fixed 1024 bits (unknown group)
 * Override: [`ssl_dhparam` option](http://nginx.org/en/docs/http/ngx_http_ssl_module.html#ssl_dhparam)

## Apache

#### < 2.4.7

 * Default: fixed 1024 bits (unknown group)
 * Override: none :cry:

#### >= 2.2.7

 * Default: fixed, depending on size of RSA key (group 2 or 14-18)
 * Override: concatenate the DH parameters to the end of the certificate file

## Dovecot

#### < 2.2.7

 * Default: random 1024 bits, regenerated every week
 * Override: none :cry:

#### >= 2.2.7

  * Default: random 1024 bits, regenerated every week
  * Override: [`ssl_dh_parameters_length` option](http://wiki2.dovecot.org/SSL/DovecotConfiguration)

## Postfix

  * Default: fixed 1024 bits (unknown group)
  * Override: [`smtpd_tls_dh1024_param_file` option](http://www.postfix.org/postconf.5.html#smtpd_tls_dh1024_param_file) (despite the name, this can accept parameters of any length)