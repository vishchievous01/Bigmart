# Bigmart

A Django storefront for browsing product categories, inspecting items and managing a shopping cart.

## Where to start

[WebApp](WebApp/urls.py) handles the customer journey. [Backend](Backend/urls.py) groups management routes under `/Backend/`. The [project router](Bigmart/urls.py) also exposes Django admin at `/admin/`.

The repository includes SQLite data and uploaded media. Work on a disposable copy, use synthetic records and keep payment testing in a sandbox. Review [the customer views](WebApp/views.py) for Razorpay configuration before testing checkout. A payment page alone does not verify settlement.

## Local preview

Use Python 3.11 in an isolated development environment. From the repository root, create a virtual environment and activate it with the command for your shell.

```sh
python -m venv .venv
# bash
source .venv/bin/activate
# Windows PowerShell users can instead run .\.venv\Scripts\Activate.ps1
python -m pip install "Django~=5.0.5" Pillow razorpay
python manage.py check
python manage.py migrate
python manage.py runserver 127.0.0.1:8000
```

The dependency list is inferred from project settings and imports. It has no lockfile. Keep this historical development setup local. Review secrets and update dependencies before any deployment.

## Check the result

Use [localhost](http://127.0.0.1:8000/). Open `/Our_products/`, choose an item and check its detail page. Use a disposable account to test `/CartPage/` and `/checkoutpage/`.

If Django reports missing tables, inspect `python manage.py showmigrations` and confirm you are using the intended database before changing it.
