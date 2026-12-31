# benvela-legal

Las páginas públicas de Benvela (antes Civipass), servidas con GitHub Pages en
https://viclop1.github.io/benvela-legal/. El repo se llamaba `civipass-legal`
hasta el 1-12-2026; con ese nombre hay ahora otro repo que solo redirige aquí,
porque la 1.0 de iOS enlaza a la dirección antigua. La app las abre desde Ajustes
(`lib/core/config/links.dart` en el repo `civipass`) y las fichas de las
tiendas enlazan a ellas.

| Página | Para qué |
| --- | --- |
| `fr/confidentialite.html` | Política de privacidad, texto de referencia |
| `en/privacy.html` | La misma política en inglés |
| `pt/privacidade.html` | La misma política en portugués europeo, íntegra: la pide la ley portuguesa |
| `fr/assistance.html`, `en/support.html`, `pt/ajuda.html` | Ayuda y contacto (Apple exige una URL de soporte que se pueda abrir) |
| `es/ayuda.html`, `ar/help.html` | La ayuda en español y en árabe. La política solo está en francés, inglés y portugués, y estas dos enlazan a las dos primeras |
| `index.html` | Portada con los ocho enlaces |

## Publicar una versión de la política

Las tres políticas llevan una línea de borrador y la fecha sin poner hasta que
la abogada da el visto bueno. Entonces:

    python3 publicar.py AAAA-MM-DD
    git commit -am "Política de privacidad vN publicada" && git push

El script se niega si queda una línea de borrador o un `[marcador]`. Un
cambio en los datos que trata la app cambia la política antes de que salga
esa versión de la app.
