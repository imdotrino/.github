# Política de seguridad · Security Policy

*Español abajo en primer lugar; English below.*

---

## Español

### Cómo reportar una vulnerabilidad

**No abras un issue público.** Usa una de estas dos vías:

1. **GitHub (preferida)** — pestaña **Security → Report a vulnerability** del repo
   afectado. Es privado, queda en el mismo sitio que el código y permite publicar
   después un aviso con CVE.
2. **Correo** — `security@dotrino.com`, con `[seguridad]` en el asunto.

Ayuda mucho si incluyes: qué pieza es (repo y versión), qué hace falta para
reproducirlo, qué consigue quien lo explota, y si ya está publicado en algún sitio.

### Qué puedes esperar

Dotrino lo mantiene **una sola persona**. Los plazos son los que se pueden cumplir,
no los que quedan bien:

| | Compromiso |
|---|---|
| Acuse de recibo | **5 días laborables** |
| Primera valoración (si es válido y cómo de grave) | **10 días laborables** |
| Arreglo de algo crítico | tan rápido como se pueda, y te lo cuento por el camino |
| Divulgación coordinada | de acuerdo contigo; por defecto, **90 días** o el arreglo, lo que llegue antes |

Si no hay respuesta en 10 días laborables, insiste — no es desdén, es una bandeja
de entrada con un solo dueño.

### Alcance

**Dentro:** el código de los repos de esta cuenta y los servicios que operamos
(`*.dotrino.com`). Interesan especialmente: la bóveda y el acta de perfil
(identidad, certificados, revocación), el sellado de secretos y de mensajes, el
proxio, y cualquier cosa que permita leer datos de un usuario sin su llave.

**Fuera:** ataques de denegación de servicio por volumen, ingeniería social,
resultados de escáneres automáticos sin impacto demostrado, y las **limitaciones
conocidas** de la sección siguiente — esas ya están documentadas y no son
hallazgos.

### Lo que hoy NO está protegido (dicho a propósito)

Preferimos escribirlo a que lo descubras tú y pierdas el tiempo:

- **No hay raíz de confianza en hardware por defecto.** La clave que cifra los
  datos en reposo se deriva de material de la propia máquina, que vive en el mismo
  disco. Sube el listón de «copiar un archivo» a «tener la máquina», pero **una
  copia del disco entero la abre**. Desde `@dotrino/vault` 0.55 se puede configurar
  un KMS por perfil, y entonces deja de ser cierto — pero no es el valor por defecto.
- **Quien tenga acceso como root a la máquina de la bóveda lo ve todo.** No hay
  enclave ni TPM que lo impida todavía.
- **El transporte no cifra por sí solo.** El proxio enruta; cifrar es cosa de cada
  app, con el sellado del pilar. **No todas las apps han migrado**, y en las que
  faltan un mensaje dirigido viaja legible para quien opere el proxio. Se está
  migrando una a una.
- **No hay certificaciones, auditorías externas ni cumplimiento normativo.** No se
  ha hecho ninguna auditoría de seguridad independiente. Si alguien te dice lo
  contrario, se lo está inventando.
- **Perder la llave maestra es perder la cuenta.** Es una decisión de diseño, no un
  fallo: no hay puerta trasera de recuperación, y no la habrá.

### Puerto seguro

Si investigas de buena fe siguiendo esta política, no vamos a emprender acciones
legales ni pedir que se te sancione. Lo que se espera a cambio:

- Sin acceder, modificar ni borrar datos que no sean tuyos. Si te topas con datos
  de otra persona, para y avísanos.
- Sin degradar el servicio para los demás (nada de fuerza bruta ni de saturarlo).
- Dando un plazo razonable antes de publicar.

Todo esto vale para lo que operamos nosotros. **No cubre a un tercero que se
autohospede el software**: ese servidor es suyo, y hace falta su permiso.

### Recompensas

**No hay programa de recompensas económicas** — el proyecto no tiene ingresos y
prometer dinero que no existe sería peor que no ofrecerlo. Lo que sí hay:
**crédito público** en el aviso y en las notas de la versión, con el nombre o el
alias que prefieras (o ninguno, si lo prefieres así).

### Versiones que reciben arreglos

**Solo la última publicada.** El ecosistema está en desarrollo activo y no se
mantienen ramas anteriores. Actualiza antes de reportar, por si ya está resuelto.

---

## English

### Reporting a vulnerability

**Please don't open a public issue.** Use one of these:

1. **GitHub (preferred)** — the **Security → Report a vulnerability** tab on the
   affected repository. Private, next to the code, and it allows publishing an
   advisory with a CVE afterwards.
2. **Email** — `security@dotrino.com`, with `[security]` in the subject.

It helps a lot to include: which piece (repo and version), what it takes to
reproduce, what an attacker gains, and whether it is already public anywhere.

### What to expect

Dotrino is maintained by **one person**. These timelines are the ones that can
actually be met:

| | Commitment |
|---|---|
| Acknowledgement | **5 business days** |
| Initial assessment (valid? how severe?) | **10 business days** |
| Fix for something critical | as fast as possible, with updates along the way |
| Coordinated disclosure | agreed with you; by default **90 days** or the fix, whichever comes first |

No answer after 10 business days? Please ping again — it is a single-owner inbox,
not indifference.

### Scope

**In scope:** code in this account's repositories and the services we operate
(`*.dotrino.com`). Of particular interest: the vault and the profile charter
(identity, certificates, revocation), secret and message sealing, the proxy, and
anything that lets someone read a user's data without their key.

**Out of scope:** volumetric denial of service, social engineering, automated
scanner output with no demonstrated impact, and the **known limitations** listed
below — those are documented, not findings.

### What is NOT protected today (stated on purpose)

We would rather write this down than have you spend time discovering it:

- **No hardware root of trust by default.** The at-rest encryption key is derived
  from material belonging to the machine itself, stored on the same disk. It raises
  the bar from "copy one file" to "own the machine", but **a full disk image opens
  it**. Since `@dotrino/vault` 0.55 a KMS can be configured per profile, which
  closes this — but it is not the default.
- **Root access on the vault machine sees everything.** There is no enclave or TPM
  in the way yet.
- **The transport does not encrypt on its own.** The proxy routes; encryption is
  each app's job, via the shared sealing primitive. **Not every app has migrated
  yet**, and in those that haven't, a directed message is readable by whoever
  operates the proxy. Migration is happening one app at a time.
- **No certifications, external audits, or regulatory compliance.** No independent
  security audit has been performed. If anyone tells you otherwise, they are making
  it up.
- **Losing the master key means losing the account.** That is a design decision, not
  a bug: there is no recovery backdoor, and there will not be one.

### Safe harbour

If you research in good faith following this policy, we will not pursue legal
action or ask for sanctions against you. In exchange we expect:

- No accessing, modifying, or deleting data that is not yours. If you stumble onto
  someone else's data, stop and tell us.
- No degrading the service for others (no brute force, no flooding).
- A reasonable window before going public.

This applies to what **we** operate. It **does not** cover a third party
self-hosting the software: that server is theirs, and you need their permission.

### Rewards

**There is no paid bug bounty** — the project has no revenue, and promising money
that does not exist would be worse than not offering it. What we do offer: **public
credit** in the advisory and release notes, under whatever name or handle you
prefer (or none at all).

### Supported versions

**Only the latest release.** The ecosystem is under active development and previous
branches are not maintained. Please update before reporting, in case it is already
fixed.
