# Studio IA — V6

Landing page complète destinée à être injectée dans une page GoHighLevel / CRM via un bloc Custom Code.

## Intégration CRM

Copier-coller ce bloc dans un élément **Custom Code** de la page CRM :

```html
<div id="studioia-landing-root" style="display:block;width:100%;min-height:100vh;background:#09070d;color:#faf7ff"></div>
<script>
(async function () {
  const pageUrl = "https://cdn.jsdelivr.net/gh/driss-as/site-fragments@main/studio-ia-v6/index.html";
  const mount = document.getElementById("studioia-landing-root");
  try {
    const response = await fetch(pageUrl);
    if (!response.ok) throw new Error("Chargement impossible");
    const source = await response.text();
    const page = new DOMParser().parseFromString(source, "text/html");

    page.head.querySelectorAll('link[rel="preconnect"], link[rel="stylesheet"], style').forEach(function (element) {
      document.head.appendChild(element.cloneNode(true));
    });

    mount.innerHTML = page.body.innerHTML;
    mount.querySelectorAll("script").forEach(function (oldScript) {
      const script = document.createElement("script");
      Array.from(oldScript.attributes).forEach(function (attribute) {
        script.setAttribute(attribute.name, attribute.value);
      });
      script.textContent = oldScript.textContent;
      oldScript.replaceWith(script);
    });
  } catch (error) {
    console.error("Erreur de chargement de la page Studio IA :", error);
    mount.textContent = "La page Studio IA n’a pas pu être chargée.";
  }
})();
</script>
```
