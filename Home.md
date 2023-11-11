# Welcome to the Adult Content Warning Extension Wiki!

**This Wiki provides detailed information about the Adult Content Warning Extension**, a Chrome extension designed to detect and warn users about adult content on websites.

---

## Installation

**Follow these steps to install the Adult Content Warning Extension**:

1. **Download the Extension**: Clone or download the extension files from our [GitHub repository](https://github.com/doganca/adult-content-warning-extension).
2. **Load the Extension in Chrome**:
   - Open Chrome and navigate to `chrome://extensions/`.
   - Enable Developer Mode.
   - Click "Load unpacked" and select the downloaded extension directory.
3. **Confirm Installation**: The extension should now be active in Chrome.

---

## Usage

**After installing the extension, it will automatically scan each website you visit**. If it detects the RTA meta tag, indicating adult content, it will display an overlay with a warning message. You can choose to continue on the site or be redirected to [google](https://google.com).

---


# Code Explanation

This section explains the current version of the code for the Adult Content Warning Extension. It's important to note that this is an initial, basic version and is intended to serve as a foundation for more advanced features in the future.

---

## content.js

The `content.js` script is the core of the extension. Here's a breakdown of its functionality:

```javascript
`// Listen for the DOMContentLoaded event, which fires when the page is fully loaded`
`document.addEventListener('DOMContentLoaded', function () {`
    `// Query for the RTA meta tag`
    `var isAdultContent = document.querySelector("meta[name='rating']");`

    `// Check if the RTA meta tag exists and its content value`
    `if (isAdultContent && isAdultContent.content === 'RTA-5042-1996-1400-1577-RTA') {`
        `// Change the background color to black`
        `document.body.style.backgroundColor = 'black';`

        `// Create an overlay div element`
        `var overlay = document.createElement('div');`
        `overlay.style.position = 'fixed';`
        `overlay.style.top = '0';`
        `overlay.style.left = '0';`
        `overlay.style.height = '100%';`
        `overlay.style.width = '100%';`
        `overlay.style.backgroundColor = 'rgba(0, 0, 0, 0.8)';`
        `overlay.style.zIndex = '1000';`
        `overlay.style.display = 'flex';`
        `overlay.style.justifyContent = 'center';`
        `overlay.style.alignItems = 'center';`
        `document.body.appendChild(overlay);`

        `// Create a div for the warning message`
        `var warningMessage = document.createElement('div');`
        `warningMessage.innerText = 'This site contains adult content. Do you wish to proceed?';`
        `warningMessage.style.color = 'white';`
        `warningMessage.style.fontSize = '30px';`
        `warningMessage.style.textAlign = 'center';`
        `warningMessage.style.marginBottom = '20px';`
        `overlay.appendChild(warningMessage);`

        `// Create 'Yes' button`
        `var yesButton = document.createElement('button');`
        `yesButton.innerText = 'Yes';`
        `yesButton.style.fontSize = '20px';`
        `yesButton.style.marginRight = '10px';`
        `yesButton.onclick = function () {`
            `overlay.style.display = 'none'; // Hide overlay on click`
        `};`
        `overlay.appendChild(yesButton);`

        `// Create 'No' button`
        `var noButton = document.createElement('button');`
        `noButton.innerText = 'No';`
        `noButton.style.fontSize = '20px';`
        `noButton.onclick = function () {`
            `window.location.href = 'https://www.google.com'; // Redirect to Google on click`
        `};`
        `overlay.appendChild(noButton);`
    `}`
`});`

## Key Points:
* Event Listener: The script waits until the DOM is fully loaded before running.
* RTA Meta Tag Detection: It checks for the RTA meta tag in the page's HTML.
* Overlay Creation: If adult content is detected, it creates an overlay with a warning message and two buttons for user interaction.


## Future Development:

**Advanced Content Analysis:** Plans to implement a more sophisticated system for detecting adult content, potentially using machine learning.
**User Feedback Integration:** Aiming to add a feature for user feedback, helping to refine detection capabilities.
**Customization Options:** We plan to allow users to customize their experience, like adding a blacklist/whitelist feature.
Remember, this is just the starting point. The goal is to develop this extension into a smarter, more user-friendly tool over time.

## Limitations and Future Improvements

### Current Limitations

- **Non-RTA Tagged Sites**: The extension may not detect adult content on sites without the RTA meta tag, such as !!🔞 [noodlemagazine.com](https://noodlemagazine.com/new-video) and 🔞!! [xdosse.com](https://xdosse.com/)
- **Reliance on Meta Tags**: Currently, detection is based solely on the presence of meta tags.

### Planned Improvements

- **Advanced Page Analysis**: Implementing AI or machine learning for better content detection.
- **User Feedback System**: Allowing users to report undetected adult content sites.
- **Custom Blacklist/Whitelist**: Enabling users to manually add or block sites.

---

## FAQ

**Q: Does the extension block adult content?**  
**A:** No, it does not block content. It merely warns the user and offers a choice to proceed or redirect.

**Q: Can I contribute to the project?**  
**A:** Absolutely! Contributions are welcome. You can fork the repository, make changes, and submit a pull request.

**Q: Will the extension work on all websites?**  
**A:** The extension works on sites that use the RTA meta tag. Its effectiveness on sites without this tag is limited.
