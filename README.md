# Checkout Form — React Hook Form + Zod

Форма оформлення замовлення на React + TypeScript із валідацією через React Hook Form і Zod.

## Реалізовано

- схема `checkoutSchema` для ПІБ, телефону, міста, способу оплати та коментаря;
- валідація в режимі `onChange` через `zodResolver`;
- динамічні класи `error` і `success` для полів;
- блокування кнопки відправлення;
- очищення форми після успішного відправлення;
- адаптивні стилі та шрифт Poppins.

```bash
npm install
npm run lint
npm run build
npm run dev
```
