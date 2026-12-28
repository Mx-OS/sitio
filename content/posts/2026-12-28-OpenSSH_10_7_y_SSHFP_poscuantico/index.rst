---
title: "OpenSSH 10.7p1 y SSHFP poscuántico: qué cambió y cómo prepararse en Enterprise Linux"
date: 2026-12-28T12:00:00-06:00
category: "Blog"
categories:
  - Blog
author: "Rénich Bon Ćirić"
description: "OpenSSH 10.7p1 suma ssh-mldsa87-p384 y cambia ssh-keygen a P-384; IANA asignó SSHFP 7 y 8. Qué implica para CentOS Stream, RHEL y Fedora rumbo a 2027."
cover: cover.jpg
---

Antes de empezar, una aclaración honesta: la Fundación MxOS todavía no publica una ISO ni redistribuye paquetes. No tenemos un
producto que actualizar hoy. Aun así, sentimos la obligación de dar seguimiento a la seguridad de Enterprise Linux y Fedora y de
informar a quienes administran sistemas en México y Latinoamérica: universidades, equipos del sector público, centros de datos y
cualquier persona que dependa de SSH para operar su infraestructura. Este texto es un informe técnico, no un anuncio de producto.

Hoy, 28 de diciembre de 2026, salió `OpenSSH 10.7p1 <https://www.openssh.com/txt/release-10.7>`__, y cinco días antes IANA
actualizó el `registro de huellas SSHFP en DNS <https://www.iana.org/assignments/dns-sshfp-rr-parameters/dns-sshfp-rr-parameters.xhtml>`__.
Juntos, estos dos cambios pasan las llaves poscuánticas de SSH de ser un experimento interesante a una tarea que conviene planear.

Qué llegó hoy con OpenSSH 10.7p1
================================

OpenSSH 10.7p1 reemplaza a 10.6p2 como versión estable. Los cambios que más importan:

* **Un segundo híbrido poscuántico**: ``ssh-mldsa87-p384``, que combina ML-DSA-87 con ECDSA P-384, llega junto con su variante de
  certificado ``ssh-mldsa87-p384-cert`` y se suma a ``ssh-mldsa44-ed25519``, estable desde OpenSSH 10.6.
* **Las firmas poscuánticas van primero por defecto**: el orden de preferencia de algoritmos de firma coloca
  ``ssh-mldsa44-ed25519`` y ``ssh-mldsa87-p384`` al principio de la lista.
* **Cambia el tipo de llave por defecto**: ``ssh-keygen`` sin ``-t`` ya no genera Ed25519; ahora genera ECDSA NIST P-384.
* **Llaves FIDO ES384**: ``sk-ecdsa-sha2-nistp384@openssh.com`` llega como opción de migración a corto plazo, mientras no existan
  tokens FIDO poscuánticos.

Conviene recordar algo que el propio proyecto OpenSSH subraya: el intercambio de llaves ya emplea ``mlkem768x25519-sha256`` por
defecto desde OpenSSH 10.0, tras haber activado el intercambio híbrido poscuántico desde la versión 9.0 con
``sntrup761x25519-sha512@openssh.com``. Las llaves de firma son la parte más nueva y menos urgente, porque no existe el riesgo de
guardar ahora y descifrar después para firmas. Aun así, los cambios de hoy alteran comportamientos por defecto, y eso sí afecta la
operación diaria.

SSHFP poscuántico: códigos 7 y 8 en IANA
========================================

El 23 de diciembre de 2026, IANA actualizó el registro de algoritmos SSHFP con dos códigos **temporales**:

* ``7`` para ``MLDSA44-Ed25519``
* ``8`` para ``MLDSA87-P384``

Ambos vencen el 23 de diciembre de 2027. OpenSSH 10.7 ya los asocia en ``dns.h`` y ``dns.c``, así que ``ssh-keygen -r`` puede
generar registros SSHFP para las nuevas llaves de servidor. Además, ``ssh`` ya no aborta la consulta SSHFP cuando encuentra un tipo
de llave sin número asignado. La especificación sigue siendo el borrador
`draft-ietf-sshm-composite-sigs <https://datatracker.ietf.org/doc/draft-ietf-sshm-composite-sigs/>`__ del grupo de trabajo SSHM de
la IETF, actualmente en revisión ``-04`` mientras la tabla de IANA referencia la revisión ``-03``; todavía no es RFC. Por eso los
códigos son temporales y conviene tratarlos como tales.

La realidad en CentOS Stream y RHEL
===================================

Aquí está el matiz importante para nuestra comunidad: **nada de esto está todavía en los paquetes de Enterprise Linux.**

* CentOS Stream 9 trae ``openssh-9.9p1-17`` y CentOS Stream 10 trae ``openssh-9.9p1-34``. RHEL 9 y 10 siguen en la rama 9.9p1.
  Ninguno soporta llaves ML-DSA, aunque el intercambio híbrido ML-KEM sí está incorporado.
* Los avisos de seguridad de Red Hat del 21 de diciembre de 2026,
  `RHSA-2026:119837 <https://access.redhat.com/errata/RHSA-2026:119837>`__ y
  `RHSA-2026:119838 <https://access.redhat.com/errata/RHSA-2026:119838>`__, incorporan correcciones sobre ramas existentes de
  Enterprise Linux, no una actualización a OpenSSH 10.7.
* En CentOS Stream 10, ``crypto-policies`` ya declara ``MLDSA44-ED25519`` y ``MLDSA87-P384`` en el módulo experimental
  ``TEST-PQ.pmod``, pero su generador para OpenSSH todavía no los traduce a directivas de servidor o cliente. En Fedora 45, el
  generador ya incluye una entrada ``MLDSA44-ED25519`` al habilitar certificados SSH, pero todavía con el nombre antiguo
  ``ssh-mldsa44-ed25519@openssh.com`` previo a OpenSSH 10.6 y sin entrada para ``ssh-mldsa44-ed25519`` ni ``ssh-mldsa87-p384``.
  Conviene revisar la política activa en cada equipo antes de suponer soporte.

Fuera de la distribución, el ecosistema avanza de forma dispareja. GitLab.com habilitó SSH poscuántico completo en diciembre de
2026, con intercambio híbrido y llaves ``ssh-mldsa44-ed25519`` de servidor y de usuario, y GitLab 19.7 acepta llaves de usuario de
ese tipo fuera del modo FIPS. En cambio, GitHub, ``libssh`` y Paramiko siguen limitados a llaves clásicas. En la práctica, quien
adopte llaves poscuánticas convivirá durante un buen tiempo con llaves clásicas.

Cambios operativos con impacto inmediato
========================================

Aunque sus servidores no tengan OpenSSH 10.7, sus estaciones de trabajo con Fedora o compilaciones propias pronto lo tendrán. Estos
son los puntos que más pueden sorprender:

* **Scripts que invocan** ``ssh-keygen`` **sin** ``-t``: si un script de aprovisionamiento asume que obtendrá Ed25519, ahora
  obtendrá ECDSA P-384. Indiquen siempre el tipo de llave de forma explícita.
* **Rutas** ``ControlPath`` **con** ``%C`` **o** ``%j``: estos especificadores se calculan de otra forma en 10.7, así que los
  sockets de multiplexación existentes dejan de coincidir después de actualizar. Esperen reconexiones y revisen configuraciones que
  dependan de esas rutas.
* **Validación más estricta en la línea de comandos**: los nombres de equipo y usuario pasados por línea de comandos ya no pueden
  llevar comodines como ``*``, ``?``, ``[`` o ``]``, y las especificaciones de ``ProxyJump`` con varios saltos ya no pueden llevar
  metacaracteres de shell. Los archivos de configuración siguen permitiendo patrones comodín.
* **MTU y PMTUD**: las firmas híbridas son grandes; rondan los 2.5 KB por firma ML-DSA-44 híbrida y 1.3 KB por llave pública, y
  ML-DSA-87 es aún mayor. Durante el intercambio de llaves, un servidor que ofrece su llave poscuántica envía cerca de 5 KB con
  ML-DSA-44 y más de 8 KB con ML-DSA-87. En túneles WireGuard, enlaces PPPoE o redes IPv6 con PMTUD roto, eso se traduce en
  conexiones que se quedan colgadas durante el saludo inicial.
* **Llaves clásicas de respaldo**: durante la transición, conserven llaves Ed25519 o P-384 y sus registros SSHFP junto a las
  nuevas. Muchos clientes y servicios todavía no entienden ML-DSA.
* **Compilaciones de OpenSSH Portable con DNSSEC**: ``--with-ldns`` ya no activa el soporte DNSSEC de LDNS; ahora se requiere
  ``--with-experimental-ldns``.
* **Fallos en** ``KnownHostsCommand``: si un ``KnownHostsCommand`` configurado devuelve error al analizarse o ejecutarse, ahora es
  un fallo fatal y la conexión se aborta.

OpenSSH también anunció lo que viene: en la próxima versión, el cliente desactivará por defecto Diffie-Hellman de campo finito, y
el servidor desactivará ECDH sobre campos primos de menos de 384 bits. Más adelante comenzará a retirar la compresión de SSH,
empezando por desactivarla por defecto en el servidor.

Lista de preparación para 2027
==============================

Nada de esto exige cambios de emergencia, pero sí trabajo ordenado:

#. **Inventaríen su flota**: registren qué versión de OpenSSH corre en cada servidor y estación con ``ssh -V``, qué tipos de llave
   admite con ``ssh -Q key``, qué algoritmos ofrece realmente cada daemon con ``sshd -T`` y aprovechen la nueva salida
   ``ssh-keyscan -O json`` de 10.7 para alimentar inventarios criptográficos.
#. **Revisen scripts y automatización**: busquen llamadas a ``ssh-keygen`` sin ``-t``, rutas ``ControlPath`` con ``%C`` o ``%j`` y
   saltos ``ProxyJump`` armados con variables.
#. **Midan la red**: prueben conexiones SSH a través de sus túneles WireGuard y enlaces IPv6 con paquetes grandes antes de ofrecer
   llaves poscuánticas en producción.
#. **Prueben primero en laboratorio**: generen y prueben llaves con ``ssh-keygen -t mldsa44-ed25519`` en máquinas virtuales con
   OpenSSH 10.6 o superior, sin tocar los paquetes de producción de CentOS Stream o RHEL.
#. **Revisen** ``crypto-policies`` **y SELinux**: confirmen si su versión de ``crypto-policies`` permite el algoritmo y que la
   nueva llave de servidor quede con el contexto ``sshd_key_t``.
#. **Planeen SSHFP con fecha de caducidad**: si publican registros con los códigos 7 u 8, recuerden que son temporales hasta el 23
   de diciembre de 2027 y mantengan siempre los registros clásicos.
#. **Den seguimiento a las distribuciones base**: vigilen los registros de cambios de ``openssh`` y ``crypto-policies`` en CentOS
   Stream 9 y 10, Fedora y los avisos de Red Hat; la actualización de rama base a OpenSSH 10.x en Enterprise Linux será el momento
   de actuar en producción.

Cierre
======

Desde la Fundación MxOS seguiremos documentando estos cambios mientras construimos nuestra propia distribución. Si administran
infraestructura en México o Latinoamérica y quieren compartir lo que encuentren en sus pruebas, escríbannos por nuestro canal de
`Telegram <https://t.me/mx_os_mx>`__ o por cualquiera de nuestros `canales de contacto </contacto>`__.
