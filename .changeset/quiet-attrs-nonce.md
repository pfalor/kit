---
'@sveltejs/kit': patch
---

fix: stop adding nonces and hashes for `<style>` elements to the `style-src-attr` CSP directive, where they have no effect
