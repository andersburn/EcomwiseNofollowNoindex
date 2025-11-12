# 🧩 Ecomwise Nofollow Noindex — Shopware 6 Extension

**A tiny Shopware 6 plugin that adds `noindex, nofollow` to every page.**
Perfect for your **dev**, **staging**, or **demo** environments — so you can test in peace without worrying about Google indexing your work.

---

## 🚀 Why use it

* Blocks indexing of non-production sites automatically
* Prevents duplicate content and SEO issues during development
* Zero configuration — just install and activate
* Works across all storefront pages

> ⚠️ **Caution:** Don’t enable this on your live shop unless you *want* to hide it from search engines.

---

## ⚙️ How it works

The extension listens for Shopware’s **page events** and injects a robots meta tag into every storefront page.

```html
<meta name="robots" content="noindex,nofollow">
```

It applies to:

* CMS pages
* Categories
* Products
* Search
* Account
* Custom routes

No template overrides or database changes required.

---

## 🧑‍💻 Installation

1. Copy the folder into your Shopware installation:

   ```bash
   custom/plugins/EcomwiseNofollowNoindex
   ```
2. Refresh plugin list:

   ```bash
   bin/console plugin:refresh
   ```
3. Install and activate:

   ```bash
   bin/console plugin:install --activate EcomwiseNofollowNoindex
   ```
4. Clear the cache:

   ```bash
   bin/console cache:clear
   ```

✅ Once active, every page will automatically include `noindex,nofollow`.

---

## 🧩 Configuration

No configuration needed.
Just activate the plugin on your **dev**, **staging**, or **demo** environment — and deactivate it on production.

*Optional:* Add HTTP Auth or IP restrictions for extra privacy.

---

## 🧠 Compatibility

* Fully compatible with **Shopware 6.x storefront**
* Works with custom themes and third-party plugins
* No changes to the database or core files

---

## 💡 Origin

This plugin is originally from **Ecomwise**, but I’ve taken it, improved it, and added my own touches to make it even simpler to use for development environments.

---

## ❓ FAQ

**Will this block crawlers completely?**
Search engines respect the `noindex` directive, but for full blocking, combine with HTTP authentication or network restrictions.

**Does it modify sitemaps or canonical tags?**
No — it only adds the robots meta tag. Your existing SEO setup stays intact.

**How do I verify it works?**
View the page source and look for:

```html
<meta name="robots" content="noindex,nofollow">
```

---

**License:** MIT
**Use case:** Development and staging environments only.

---

🛠️ *Built for peaceful testing and development — so production can stay open for business.*
