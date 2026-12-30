# automix-updates
Descargas y actualizaciones de AutoMix para Android

## Ajustes remotos de la barra inferior

Desde AutoMix 0.2.17, edita `ui-config.json` en la rama `main` de este repositorio para cambiar la barra inferior. Por ejemplo, cambia `bottomBar.bottomMarginDp` de `8` a `12` para dejar 4 dp más de espacio debajo de la barra. Después de guardar el cambio, vuelve a AutoMix desde otra aplicación. La app consulta el archivo al entrar en primer plano y GitHub puede tardar unos minutos en servir la edición.

Conserva `schemaVersion` en `1`. Los ajustes deben ser números enteros. Cada campo omitido toma su valor original. Si el archivo es inválido o el teléfono está sin conexión, la app usa la última configuración válida guardada o los valores originales.

| Ajuste | Qué cambia | Rango |
| --- | --- | --- |
| `horizontalMarginDp` | Espacio a ambos lados de la cápsula | 0–28 dp |
| `bottomMarginDp` | Espacio debajo de la cápsula | 0–24 dp |
| `heightDp` | Alto de la cápsula | 60–88 dp |
| `horizontalPaddingDp` | Relleno a ambos lados dentro de la cápsula | 0–12 dp |
| `verticalPaddingDp` | Relleno superior e inferior dentro de la cápsula | 0–16 dp, dejando al menos 48 dp de alto para las pestañas |
| `indicatorInsetDp` | Espacio a los lados del indicador de la pestaña | 0–8 dp |
| `iconSizeDp` | Tamaño del icono de cada pestaña | 16–24 dp |
| `iconLabelGapDp` | Separación entre icono y texto | 0–8 dp |
| `animationDurationMs` | Duración del deslizamiento del indicador | 0–700 ms |
