## Front-end 
Our front-end consist of 

- HTML: index.html, wordcloud.html, customer_reviews.html, upload_csv.html
- JS: dashboard.js, wordcloud.js, customer_review.js, upload_csv.js
- css: styles.css

Reason for this structure:

1) Breaking down the front-end into multiple HTML and JavaScript files enhances its modularity and maintainability. Each file represents a specific feature or component, making the codebase easier to understand, navigate, and modify. 

2) Organising code into smaller files fosters better collaboration among team members. With clear file organization, multiple people can work on different parts of the application simultaneously, reducing conflicts and enhancing team efficiency. 

3) Multiple HTML and JavaScript files provide a scalable architecture for the project. This approach enables us to organise the codebase effectively and add new features or components without compromising its structure. It also facilitates the incorporation of third-party libraries or frameworks, ensuring that the application remains flexible and adaptable to future changes and enhancements.




How the different components of our frontend work together:

### HTML 

Our web application's structure is laid out in HTML across four main files:

- index.html: Serves as the dashboard's homepage.
- wordcloud.html: Utilized for rendering the word cloud visualization.
- customer_reviews.html: Displays customer reviews and feedback.
- upload_csv.html: Provides the interface for users to upload CSV files.

These HTML files are interconnected through navigational links, usually in a menu or sidebar, allowing our users to click and move between the different segments of the application.

### CSS 

- styles.css: This one CSS file gives a universal look and feel to our web application. It is linked within the <head> section of each HTML file, ensuring consistent styling across:

  - The header and the main layout.
  - The navigation elements.
  - Buttons, forms, and tables found within the index.html, wordcloud.html, customer_reviews.html, and upload_csv.html.

### JavaScript

Each HTML file is associated with a corresponding JavaScript file that dictates its behavior:

- dashboard.js: Linked to index.html, this script handles data summaries on the dashboard.
- wordcloud.js: This script is utilized in wordcloud.html to generate and control word cloud visualizations from user data.
- customer_review.js: Associated with customer_reviews.html, it likely manages searching, filtering, and sorting functionalities within the customer reviews table.
- upload_csv.js: Linked to upload_csv.html, it handles the file selection, upload process, feedback, and error messaging.

The inclusion of each JavaScript file is at the bottom of the <body> section of its corresponding HTML page using a <script src="..."> tag.

Within the GXS Dashboard, elements like buttons or menu items in index.html would act as links to wordcloud.html, customer_reviews.html, and upload_csv.html, by using <a> tags with href attributes pointing to these HTML files, creating the navigational structure of the app.

The styles.css file is referenced in each HTML file's <head> section to apply global styles, ensuring all pages have the same header, font, color scheme, and more.

Each JavaScript file (e.g., dashboard.js, wordcloud.js, etc.) is responsible for adding functionality to its related HTML file. They add event listeners for user actions, communicate with the server, and update the user interface accordingly.

When a user interacts with the app (for example, uploading a file through upload_csv.html), the upload_csv.js captures the user's file input, handles the uploading process, and if needed, other scripts (like dashboard.js) will update the dashboard view (index.html) with new data visualizations or summaries based on the uploaded file.