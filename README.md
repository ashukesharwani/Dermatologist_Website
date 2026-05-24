# Aura Dermatology & Aesthetics

A premium, highly responsive, single-page medical-spa website designed for **Aura Dermatology & Aesthetics**. Optimized with beautiful Playfair Display headings, soft sand accents, a glassmorphic floating header, an interactive services section, dynamic Unsplash fallbacks, and a floating WhatsApp badge.

---

## 🛠️ Folder Structure

```text
Dermatologist_Website/
│
├── .github/
│   └── workflows/
│       └── deploy.yml          # GitHub Actions CI/CD Pipeline
│
├── assets/
│   └── images/                 # Drop your image assets here
│       ├── doctor.jpg          # Dr. Prachi Gaikwad profile
│       ├── service1.jpg        # Clinical Acne Therapy image
│       ├── service2.jpg        # Anti-Aging image
│       ├── service3.jpg        # Cancer Screenings image
│       ├── social1.jpg
│       ├── social2.jpg
│       ├── social3.jpg
│       └── social4.jpg
│
├── index.html                  # Core application file (HTML, CSS, JS)
└── README.md                   # Documentation guide
```

---

## 🚀 Automated CI/CD Deployment (GitHub Actions)

This project is pre-configured with a state-of-the-art **CI/CD Pipeline** using GitHub Actions (`.github/workflows/deploy.yml`). 

Whenever you push modifications or drag-and-drop new files to the `main` branch of your GitHub repository, **GitHub will automatically build, optimize, and deploy the latest changes to your public web address.**

### ⚙️ How to Activate Your Pipeline
To enable the pipeline to publish your site automatically, complete these two quick settings inside your GitHub repository page:

1. Click on the **Settings** tab (the gear icon on your repository menu bar).
2. On the left navigation panel, click **Pages**.
3. Under **Build and deployment**:
   * Change the **Source** dropdown selection from *Deploy from a branch* to **GitHub Actions**.
4. That's it! 

The next time you push updates (or when you push for the first time), GitHub will trigger the workflow under the **Actions** tab, deploy your files securely, and show your live link at the top of the Pages screen!

---

## 🔒 Hiding & Configuring Secrets (WhatsApp & Social Handles)

To avoid hardcoding your real clinic phone number or custom social media IDs in the public source code, the pipeline supports **GitHub Repository Secrets**. 

If these secrets are set, our automated CI/CD pipeline will dynamically overwrite the code placeholders and inject your private credentials *only* during the deployment build! If they are not set, it gracefully falls back to the active offline mock values already in the code.

### 🔑 How to Add Your Secrets:
1. Open your repository on the **GitHub website**.
2. Click the **Settings** gear icon in the top menu.
3. In the left-hand menu under **Security**, expand **Secrets and variables** and click **Actions**.
4. Click **New repository secret** (the green button on the top right) to add each of these:
   * **Name**: `WHATSAPP_NUMBER`
     * **Value**: Your live international format phone number (e.g., `919172486695` with no spaces or `+`).
   * **Name**: `INSTAGRAM_HANDLE`
     * **Value**: Your official Instagram username (e.g., `myclinic`).
   * **Name**: `FACEBOOK_HANDLE`
     * **Value**: Your official Facebook page ID or slug (e.g., `myclinic`).
5. Click **Add secret** for each.

Now, your personal details are completely secure and customizable without leaking private phone numbers to public search scrapers!
