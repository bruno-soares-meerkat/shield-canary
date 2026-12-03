# shield-canary

Repositório **canário** do Meerkat Shield (prova diária, ADR-026).

Ele depende **de propósito** de `next@15.2.2`, afetado pela CVE-2025-29927 (no catálogo KEV da CISA). Todo dia o
Shield escaneia este repositório pelo pipeline implantado e confere que a vulnerabilidade é encontrada e o alerta sai.
Se algo falhar, o Shield avisa que o radar não é confiável.

**Não instale, não copie, não faça deploy.** Não há código aqui — só o manifesto.
