---
sd_hide_title: True
---

# Overview

::::{grid}
:reverse:
:gutter: 3 4 4 4
:margin: 1 2 1 2

:::{grid-item}
:columns: 12 4 4 4

```{image} _static/idpy-logo.png
:width: 200px
:class: sd-m-auto
:name: landing-page-logo
```

:::

:::{grid-item}
:columns: 12 8 8 8
:child-align: justify
:class: sd-fs-5

```{rubric} Satosa
```

A configurable proxy for translating between different authentication protocols such as SAML2, OpenID Connect and OAuth2

````{div} sd-d-flex-row

```{button-ref} intro
:ref-type: doc
:color: primary
:class: sd-rounded-pill sd-mr-3

Get Started
```

```{button-ref} roadmap
:ref-type: doc
:color: secondary
:class: sd-rounded-pill

Learn More
```

````

:::

::::

---

## What it's for
- **SAML2<->SAML2** : There are SAML2 service providers for example Box which is not able to handle
multiple identity providers

- **SAML2<->Social logins** : This setup makes it possible to connect a SAML2 service provider to multiple
social media identity providers such as Google and Facebook

## What it isn't

Satosa is not an authentication protocol but rather a middleman between different authentication protocols

## Status

| Maintained? | Maintainers | Python | Latest release |
|---|---|---|---|
| yes | Ivan Kanakarakis | >=3.11 | v8.6.0 | 

## Standards implemented
| Spec | Version | Support | Notes |
|---|---|---|---|
| <SAML 2.0 Core> | <2.0> | Not specified | Saml2 Frontend and Backend |
|OpenID Connect | Not specified | Not specified	| OIDC frontend and backend |



## How it fits with other IdentityPython projects
- **Depends on:** libffi-dev libssl-dev xmlsec1
- **Used by:** 

## Install
    pip install satosa


```{toctree}
:hidden:

intro
security
release
```
```{toctree}
:hidden:
:caption: How-to guide

```

```{toctree}
:hidden:
:caption: Appendices

apidocs/index
bibliography
credits
roadmap
charter
contributing
```
