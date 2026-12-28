---
title: "OpenSSH 10.7p1 y SSHFP poscuántico: qué cambió y cómo prepararse en Enterprise Linux"
date: 2026-12-28T12:00:00-06:00
category: "Blog"
categories:

  - Blog

author: "Rénich Bon Ćirić"
description: "OpenSSH 10.7p1 trae ssh-mldsa87-p384, prefiere firmas poscuánticas por defecto y cambia el tipo de llave de ssh-keygen; IANA asignó códigos SSHFP temporales 7 y 8. Qué significa para CentOS Stream, RHEL y Fedora, y cómo prepararse para 2027."
cover: cover.jpg
----------------

Antes de empezar, una aclaración honesta: la Fundación MxOS todavía no publica una ISO ni redistribuye paquetes. No tenemos un
producto que actualizar hoy. Aun así, sentimos la obligación de dar seguimiento a la seguridad de Enterprise Linux y Fedora y de
informar a quienes administran sistemas en México y Latinoamérica: universidades, equipos del sector público, centros de datos y
cualquier persona que dependa de SSH para operar su infraestructura. Este texto es un informe técnico, no un anuncio de producto.

Hoy, 28 de diciembre de 2026, salió OpenSSH 10.7p1, y cinco días antes IANA actualizó el registro de huellas SSHFP en DNS. Juntos,
estos dos cambios mueven las llaves poscuánticas de SSH de "experimento interesante" a "algo que hay que planear".

Qué llegó hoy con OpenSSH 10.7p1
================================
OpenSSH 10.7p1 reemplaza a 10.6p2 como versión estable. Los cambios que más importan:

* **Un segundo híbrido poscuántico:** ``ssh-mldsa87-p384`` (ML-DSA-87 combinado con ECDSA P-384, con su variante de certificado
  ``ssh-mldsa87-p384-cert``) se suma a ``ssh-mldsa44-ed25519``, que es estable desde OpenSSH 10.6.
* **Las firmas poscuánticas van primero por defecto:** el orden de preferencia de algoritmos de firma pone
  ``ssh-mldsa44-ed25519`` y ``ssh-mldsa87-p384`` al principio de la lista.
* **Cambia el tipo de llave por defecto:** ``ssh-keygen`` sin ``-t`` ya no genera Ed25519; ahora genera ECDSA NIST P-384.
* **Llaves FIDO ES384:** ``sk-ecdsa-sha2-nistp384@openssh.com`` llega como opción de migración a corto plazo, mientras no existan
  tokens FIDO poscuánticos.

Conviene recordar algo que el propio proyecto OpenSSH subraya: el intercambio de llaves (KEX) ya es resistente a ataques cuánticos
por defecto desde OpenSSH 10.0, con ``mlkem768x25519-sha256``. Las llaves de firma son la parte más nueva y menos urgente, porque
no existe el riesgo de "guardar ahora, descifrar después" para firmas. Aun así, los cambios de hoy alteran comportamientos por
defecto, y eso sí afecta a la operación diaria.

SSHFP poscuántico: códigos 7 y 8 en IANA
========================================
El 23 de diciembre de 2026, IANA actualizó el registro de algoritmos SSHFP con dos códigos **temporales**:

* ``7`` para ``MLDSA44-Ed25519``
* ``8`` para ``MLDSA87-P384``

Ambos vencen el 23 de diciembre de 2027. OpenSSH 10.7 ya los asocia en ``dns.c``, así que ``ssh-keygen -r`` puede generar
registros SSHFP para las nuevas llaves de servidor. Además, ``ssh`` ya no aborta la consulta SSHFP cuando encuentra un tipo de
llave sin número asignado. La especificación sigue siendo un borrador de la IETF
(``draft-ietf-sshm-composite-sigs-04``, grupo de trabajo SSHM); todavía no es RFC. Por eso los códigos son temporales y conviene
tratarlos como tales.

La realidad en CentOS Stream y RHEL
===================================
Aquí está el matiz importante para nuestra comunidad: **nada de esto está todavía en los paquetes de Enterprise Linux.**

* CentOS Stream 9 trae ``openssh-9.9p1-17`` y CentOS Stream 10 trae ``openssh-9.9p1-34``. RHEL 9 y 10 siguen en la rama 9.9p1.
  Ninguno soporta llaves ML-DSA (el KEX híbrido ML-KEM sí está incorporado).
* Los avisos de Red Hat del 21 de diciembre, ``RHSA-2026:119838`` y ``RHSA-2026:119837``, son correcciones de seguridad
  incorporadas a las versiones existentes, no una actualización a OpenSSH 10.7.
* Los generadores de ``crypto-policies`` en Fedora ya conocen ``MLDSA44-ED25519``, pero no pudimos confirmar que las versiones
  de EL lo incluyan. Revísenlo en sus propios equipos antes de suponer nada.

Fuera de la distribución, el ecosistema avanza de forma dispareja. GitLab.com habilitó SSH poscuántico completo el 18 de
diciembre de 2026 (KEX híbrido y llaves ``ssh-mldsa44-ed25519`` de servidor y de usuario), y GitLab 19.7 acepta llaves de usuario
de ese tipo fuera del modo FIPS. En cambio, GitHub, ``libssh`` y Paramiko siguen siendo clásicos en cuanto a llaves. En la
práctica, quien adopte llaves poscuánticas va a convivir durante un buen tiempo con llaves clásicas.

Cambios operativos que pueden morder
====================================
Aunque sus servidores no tengan OpenSSH 10.7, sus estaciones de trabajo con Fedora o compilaciones propias pronto lo tendrán.
Estos son los puntos que más pueden sorprender:

* **Scripts que llaman a ssh-keygen sin -t.** Si un script de aprovisionamiento asume que obtendrá Ed25519, ahora obtendrá
  P-384. Siempre indiquen el tipo de llave de forma explícita.
* **ControlPath con %C o %j.** Estos tokens se calculan de otra forma en 10.7, así que los sockets de multiplexación existentes
  dejan de coincidir después de actualizar. Esperen reconexiones y revisen configuraciones que dependan de esas rutas.
* **Validación más estricta en la línea de comandos.** Los nombres de equipo y usuario en la línea de comandos ya no pueden
  llevar metacaracteres de glob (``*``, ``?``, ``[``, ``]``), y las especificaciones de ``ProxyJump`` con varios saltos
  ya no pueden llevar metacaracteres de shell. Los archivos de configuración siguen permitiendo globs.
* **MTU y PMTUD.** Las firmas híbridas son grandes: alrededor de 2.5 KB por firma ML-DSA-44 híbrida y 1.3 KB por llave pública
  (ML-DSA-87 es más grande todavía). Un servidor que ofrece su llave poscuántica envía cerca de 5 KB en su primera respuesta. En
  túneles WireGuard, enlaces PPPoE o redes IPv6 con PMTUD roto, eso se traduce en conexiones que se quedan colgadas durante el
  saludo inicial.
* **Mantengan llaves clásicas de respaldo.** Durante la transición, conserven llaves Ed25519 o P-384 y sus registros SSHFP junto
  a las nuevas. Muchos clientes y servicios todavía no entienden ML-DSA.
* **Compilaciones portables con DNSSEC.** ``--with-ldns`` ya no activa el soporte DNSSEC de LDNS; ahora se requiere
  ``--with-experimental-ldns``. Además, si un ``KnownHostsCommand`` configurado falla, ahora es un error fatal.

OpenSSH también anunció lo que viene: en la próxima versión, el cliente desactivará por defecto Diffie-Hellman de campo finito, y
el servidor desactivará ECDH sobre campos primos de menos de 384 bits. Más adelante comenzará a retirar la compresión de SSH,
empezando por desactivarla por defecto en el servidor.

Lista de preparación para 2027
==============================
Nada de esto exige cambios de emergencia, pero sí trabajo ordenado:

1. **Inventario.** Registren qué versión de OpenSSH corre en cada servidor y estación (``ssh -V``, ``ssh -Q key``) y qué
   algoritmos ofrece realmente cada daemon (``sshd -T``).
2. **Revisen scripts y automatización.** Busquen llamadas a ``ssh-keygen`` sin ``-t``, rutas ``ControlPath`` con ``%C`` o
   ``%j`` y saltos ``ProxyJump`` armados con variables.
3. **Midan la red.** Prueben conexiones SSH a través de sus túneles WireGuard y enlaces IPv6 con paquetes grandes antes de
   ofrecer llaves poscuánticas en producción.
4. **Laboratorio primero.** Prueben llaves ``mldsa44-ed25519`` en máquinas virtuales con OpenSSH 10.6 o superior, sin tocar
   los paquetes de producción de CentOS Stream o RHEL.
5. **Revisen crypto-policies y SELinux.** Confirmen si su versión de ``crypto-policies`` permite el algoritmo y que la nueva
   llave de servidor quede con el contexto ``sshd_key_t``.
6. **Planeen SSHFP con fecha de caducidad.** Si publican registros con los códigos 7 u 8, recuerden que son temporales hasta el
   23 de diciembre de 2027 y mantengan siempre los registros clásicos.
7. **Den seguimiento a upstream.** Vigilen los changelogs de ``openssh`` y ``crypto-policies`` en CentOS Stream 9 y 10, Fedora y
   los avisos de Red Hat; el rebase a OpenSSH 10.x en EL será el momento de actuar en serio.

Cierre
======
Desde la Fundación MxOS seguiremos documentando estos cambios mientras construimos nuestra propia distribución. Si administran infraestructura en México o Latinoamérica y quieren compartir lo que encuentren
en sus pruebas, nos encantará escucharles.
