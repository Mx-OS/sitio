---
title: "Inicio"
date: 2025-05-26T12:06:45-06:00

# El texto de la portada vive en estos campos; la plantilla está en layouts/_default/index.html.
# Los campos "texto" aceptan Markdown en línea (por ejemplo **negritas**).
portada:
  titulo: "Soberanía tecnológica para México"
  texto: "Construyendo una distribución GNU/Linux segura, abierta, **100% replicable y 100% documentada** para la soberanía tecnológica de México."
  acciones:
    - texto: "Explora y participa"
      url: /acerca
    - texto: "¡Apóyanos en Liberapay!"
      url: https://liberapay.com/MxOS
  aguila: "Águila MxOS formada por 336 cuadros, uno por cada paquete base de mxos0"
  terminal:
    comando: "koji list-tagged mxos0 --quiet | wc -l"
    salida: "336"
    nota: "Cada cuadro del águila es un paquete base compilado y firmado."

linea:
  titulo: "Línea MxOS"
  ruta: "CentOS Stream 10 → auto-hospedaje"
  # estado: hecha, actual o pendiente
  estaciones:
    - nombre: "CentOS Stream 10"
      detalle: "Base técnica de origen"
      estado: hecha
    - nombre: "Generación 1 · mxos0"
      detalle: "336 paquetes · completada junio 2026"
      estado: hecha
    - nombre: "Generación 2 · mxos10"
      detalle: "Siguiente estación · en curso"
      estado: actual
    - nombre: "Auto-hospedaje"
      detalle: "Destino: MxOS construido con lo propio"
      estado: pendiente

vision:
  titulo: "Visión y enfoque"
  texto: "Seis principios en capas, como el vidrio volcánico: cada una sostiene a la siguiente."
  # icono: archivo en static/images/marca/ (sin extensión)
  principios:
    - titulo: "Soberanía Tecnológica"
      texto: "Reducir la dependencia tecnológica externa y fortalecer las capacidades locales con software libre."
      icono: cuadro-llave
    - titulo: "Replicabilidad al 100%"
      texto: "Aprendemos y desciframos cómo se construye CentOS Stream 10 para volvernos 100% replicables por cualquier persona o institución."
      icono: cuadro-replica
    - titulo: "Aprendizaje y Documentación Abierta"
      texto: "Documentamos el 100% de nuestro aprendizaje e ingeniería paso a paso, sin cajas negras, para que quien sea pueda hacer lo mismo."
      icono: cuadro-libro
    - titulo: "Seguridad y Auditabilidad"
      texto: "Un sistema verificable y confiable para el sector público, las empresas, la academia y la ciudadanía."
      icono: cuadro-escudo
    - titulo: "Adaptación Local"
      texto: "Integración directa con las necesidades operativas, educativas y normativas de México."
      icono: cuadro-lugar
    - titulo: "Comunidad Abierta"
      texto: "Fomentando un ecosistema nacional de colaboración técnica, investigación y servicios profesionales locales."
      icono: cuadro-red

espejos:
  etiqueta: "fase experimental"
  titulo: "Espejos de obsidiana"
  texto: "Nuestra red comunitaria de espejos distribuye paquetes de Fedora y CentOS Stream 10 sobre IPFS. Como un espejo de obsidiana, cada nodo refleja exactamente el mismo contenido."
  hechos:
    - clave: "contenido"
      texto: "Bloques criptográficos (CID) que se deduplican solos."
    - clave: "entre pares"
      texto: "Si tu vecino de red ya lo descargó, llega a velocidad local."
    - clave: "dnslink"
      texto: "mirrors.mx-os.mx siempre apunta al árbol más reciente."
  mapa: "Mapa de México en puntos"
  pie: "mirrors.mx-os.mx · IPFS + DNSLink · puente HTTP para DNF"
  url: https://mirrors.mx-os.mx/

para_quien:
  titulo: "¿Para quién?"
  texto: "MxOS es ideal para el sector público, empresas, instituciones educativas y usuarios que buscan una alternativa GNU/Linux robusta, gratuita y adaptada a nuestro entorno."
  # icono: gobierno, empresa, educacion o persona
  publicos:
    - nombre: "Sector público"
      icono: gobierno
    - nombre: "Empresas"
      icono: empresa
    - nombre: "Educación"
      icono: educacion
    - nombre: "Usuarios"
      icono: persona

publicaciones:
  titulo: "Últimas publicaciones"
  todas: "Ver todas las publicaciones"

unete:
  titulo: "Únete al proyecto"
  texto: "En MxOS todas las manos cuentan, **sin importar tu edad**: buscamos tanto a **personas con experiencia** como a **quienes quieran aprender** con nosotros, además de apoyo en infraestructura, gestión, comunidad e investigación."
  acciones:
    - texto: "Conoce cómo colaborar"
      url: /colabora
    - texto: "Únete en Telegram"
      url: https://t.me/mx_os_mx
  aviso:
    etiqueta: "se busca hogar"
    titulo: "Dos servidores donados buscan centro de datos"
    texto: "¿Tienes espacio y conectividad? Escríbenos y súmate a la soberanía tecnológica."
    imagen: "Ilustración representativa de dos servidores de montaje en bastidor"
    url: /contacto
  cuadro: "← cuadro 337: tú"
---
