# Week-1-Project

A complete five-page HTML website.

1. Created Home page with full landmark structure, hero section, three-column features section,three testimonials using blockquote with cite,full metadata.
2. Created About page and included company history using distributed list ,then added mission statement,values section and address.
3. Built the Services page with three service articles and a comparison table of the three services across ten criteria.
4. Created Team page consisting of a twelve member team - each a figure with a placeholder image, member name, role , bio and grouped into two departments.
5. Created Contact page using a full accessible contact form and included a iframe Google Maps embed with title attribute. Added an address element for physical address.
6. Ensured every page has the same navigation with aria-current='page' on the correct link for each page.
7. Ensured every page has unique,descriptive title, meta description, consistent footer and successfully ran accessibility and validation tests.

## Screenshot

![Screenshot of the Home Page](images/screenshot.png)


## List of Pages

1. **Home Page** - Contains full landmark structure, hero section, three-column features section, three testimonials.
2. **About Page** - Contains company history containing year/event pairs,mission statement,values sections and address.
3. **Team Page** - Contains twelve team member cards - each with a figure ,name,role,bio and grouped into two departments. Address also included.
4. **Services Page** - Contains three service articles and a comparison table of the three services across ten criteria.
5. **Contact Us Page** - Contains a full accessible contact form. Included an iframe Google Maps embed with title attribute. Added a physical address.

## Tech Used

1. HTML
2. Internal CSS

## How to Open Locally

### Step 1: Clone the Repository Locally

1. Copy this repository URL: git@github.com:yasin-vonnue/Week-1-Project.git
2. Open your terminal and run the clone command:

```
git clone git@github.com:yasin-vonnue/Week-1-Project.git

```

3. Move into the downloaded project directory:

```
cd <REPOSITORY_NAME>
```

### Step 2: Open the HTML Page

Once the files are on your computer, choose one of the following methods to view the HTML page.

#### Method A: Double-Click via File Manager(Quickest)

- Open your computer's file explorer(Finder on Mac, File Explorer on Windows).
- Navigate to the cloned repository folder.
- **Double-Click** the HTML file(usually index.html), and it will open automatically in your default web browser.

#### Method B: Use the Terminal(Command Line)

You can instruct your operating system to launch the file directly from your terminal session.

- **Mac:** `open index.html`
- **windows(Command Prompt):** `start index.html`
- **Windows(PowerShell):** `Start-Process index.html`
- **Linux:** `xdg-open index.html`

#### Method C: Use VS Code "Live Server" (Best for Developers)

If your HTML file links to local stylesheets, scripts, or APIs, opening it as a raw file may trigger security errors (CORS issues). Running a local server bypasses this.

1. Open the cloned folder inside Visual Studio Code.
2. Click on the Extensions icon on the left sidebar (or press `Ctrl+Shift+X` / `Cmd+Shift+X`.
3. Search for and install **Live Server** by Ritwick Dey.
4. Open your HTML file, then click the **Go Live** button in the bottom right corner of the window.
5. Your browser will instantly open a local testing server (typically at `http://127.0.0.1:5500`).
