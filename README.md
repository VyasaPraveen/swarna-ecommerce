# SWARNA — Live Gold & Silver Jewellery

A live weight-based jewellery e-commerce storefront: set today's gold & silver rate
and the entire catalogue reprices to the exact gram, instantly.

## Live sites

| Site | URL |
|------|-----|
| **Storefront demo (MVP)** | https://jewellery-ecommerce-15913.web.app |
| **Project estimate & packages** | https://swarna-estimate.web.app |

## Structure

```
public/          # Storefront MVP (Firebase hosting target: main)
  index.html
estimate/        # Estimate & packages page (Firebase hosting target: estimate)
  index.html
firebase.json    # Multi-site hosting config
.firebaserc      # Project + hosting target mapping
```

Both pages are self-contained HTML (inline CSS + JS), responsive, and theme-aware
(light/dark).

## Deploy

Deploy targets independently so one never affects the other:

```bash
# Storefront only
firebase deploy --only hosting:main

# Estimate page only
firebase deploy --only hosting:estimate

# Both
firebase deploy --only hosting
```

Firebase project: `jewellery-ecommerce-15913`.
