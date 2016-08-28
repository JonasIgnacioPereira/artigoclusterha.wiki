Configuração do Cliente Log:

**1 – Configure o rc.conf:**

ee /etc/rc.conf

syslogd_enable=”YES”

**2 - Inicie o servidor do syslog:**

service syslogd start

pgrep syslog

**OBS:** Caso deseje efetuar a configuração de um servidor central para recebimento de Logs de vários clientes, acesse o manual pertencente ao handbook através do link: https://www.freebsd.org/doc/handbook/configtuning-syslog.html 