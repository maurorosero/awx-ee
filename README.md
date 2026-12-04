# awx-ee — execution environment propia

Una capa fina sobre la imagen oficial de AWX. **No** es un fork del proyecto de
upstream: eso fue lo que era hasta 2022, y dejó de construir cuando la imagen base
cambió de familia.

## La regla

| Qué | Dónde | Por qué |
|---|---|---|
| Collections que usan **dos o más** proyectos | esta imagen | una sola versión auditada para todos |
| Collections que usa **un solo** proyecto | `collections/requirements.yml` de ese proyecto | viaja y se versiona con el código que la usa |
| **Librerías de Python** y paquetes del sistema | esta imagen, siempre | un job no puede instalarlos desde el proyecto |

La última fila es la que obliga a tocar la imagen aunque la collection sea de un
solo proyecto: `synthesio.ovh` vive en `infra-ovh`, pero necesita `python-ovh`, y
eso solo entra acá.

## Qué trae

- Base: `quay.io/ansible/awx-ee:24.6.1` — ya incluye ansible-core, ansible-runner,
  receptor y el catálogo de collections de AWX.
- `ovh==1.2.0` (pip), por los módulos de `synthesio.ovh`.
- Paquetes del sistema declarados para **dpkg y rpm**, porque la base cambió de
  familia y declarar una sola fue exactamente lo que rompió la versión anterior.

## Construir

La imagen se construye en CI, no en local: `ansible-builder` necesita un motor de
contenedores.

Después de clonar, instalar los hooks del gate de secretos:

```bash
pre-commit install --hook-type pre-commit --hook-type pre-push
```

Los hooks viven en `.git/hooks`, que no se versiona: un clon sin este comando no
tiene gate, y el push no avisa.

```bash
gh workflow run build.yml --repo maurorosero/awx-ee --ref devel
```

En local, con podman o docker instalado:

```bash
python -m pip install "ansible-builder>=3,<4"
ansible-builder build -f execution-environment.yml -t awx-ee:local --container-runtime podman
```

## Usarla en AWX

1. En AWX: **Administration → Execution Environments → Add**, con
   `ghcr.io/maurorosero/awx-ee:latest` y una credencial de registro si el paquete
   queda privado.
2. Asignarla en el *job template* del proyecto.
3. En el proyecto, dejar activo **Update Revision on Launch**, o las collections
   del proyecto quedan cacheadas en la versión vieja y no avisa.
4. En *Jobs settings* del sistema, **Enable Collections Download** activo, si se
   usan collections por proyecto.

## Subir la versión base

Cuando AWX pase a una versión nueva, se cambia el tag en
`execution-environment.yml` —`quay.io/ansible/awx-ee:<versión>`— y se reconstruye.
La etiqueta debe acompañar a la versión de AWX que corre el job: mezclarlas es la
forma más silenciosa de tener un módulo distinto al que creés.

<!-- prueba de que un cambio de documentacion no reconstruye la imagen -->
