# AMH Rental Inquiry Website

## How to Upload Correctly

After you unzip this file you will see a folder named `amh-rental-site`.

**Upload ONLY the files that are INSIDE that folder** to the root of your GitHub repository.

Your GitHub repository must look EXACTLY like this:

```
your-repo-name/
├── index.html
├── form.html
├── thank-you.html
├── styles.css
├── logo.png
├── logo-white.png
├── favicon.ico
├── favicon-16.png
├── favicon-32.png
├── apple-touch-icon.png
├── icon-192.png
└── README.md
```

---

## ACTIVATE THE FORM (Required – takes 1 minute)

The form now uses **Web3Forms** (more reliable than FormSubmit).

1. Go to → https://web3forms.com
2. Enter this email: **officedeskonline615@gmail.com**
3. Click **Create Access Key**
4. Copy the Access Key they give you
5. Open `form.html` in a text editor
6. Find this line:
   ```html
   <input type="hidden" name="access_key" value="YOUR_ACCESS_KEY_HERE">
   ```
7. Replace `YOUR_ACCESS_KEY_HERE` with the real Access Key
8. Save the file and re-upload `form.html` to GitHub

After this one-time setup, every form submission will:
- Arrive in **officedeskonline615@gmail.com**
- Automatically redirect the renter to the Thank You page

---

## Pages

- **Home** (`index.html`)
- **Form** (`form.html`) – includes Comment section
- **Thank You** (`thank-you.html`)
