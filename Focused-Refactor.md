*This page details a focused refactor that was done on part of the existing codebase in Student Toolbox v1.20.4.*
# ✏️ Styling Refactor 🎨
For the recent refactor of the Student Toolbox application, we focused on improving the maintainability of the styling, as this is a critical aspect of user experience. We thought this would be a priority as an application targeting students is a highly competitive space, and as students ourselves, we found ourselves preferring applications with clearer and aesthetically appealing UI. The core of this refactor involved introducing CSS variables to make our stylesheets more modular, reusable, and easier to maintain. This makes new additions to the code easier, and can easier fit in with the overall UI theme.

## What Was Changed
Before the refactor, much of the styling was hardcoded, with colours, fonts, and spacing repeated throughout the files. This made it quite difficult when we were making the application mobile friendly, as it was hard to maintain consistency and increased the risk of introducing visual bugs. To address this, we focused on condensing the CSS files, and introducing variables that encapsulate common design choices such as colours, font sizes, and spacing. 

For example, instead of hardcoding some of the frequently used colours across different files, we declared variables at the start of the file. Below shows a snippet of code from `timetable.css` where attributes were defined as:
```
:root {
  /* Color Variables */
  --primary-color: #3788d8;
  --primary-color-hover: #2b6ba8;
  --cancel-color: #ccc;
  --cancel-color-hover: #999;
  --text-color-dark: #333;
  --input-border-color: #ccc;

  /* Spacing and Dimensions */
  --padding-large: 2em;
  --padding-medium: 1em;
  --padding-small: 0.75em;
  --margin-horizontal-large: 10%;
  --margin-horizontal-medium: 5%;
  --margin-horizontal-small: 35px;
  --input-width: 80%;
  --input-padding: 0.5em;
  --border-radius: 8px;
  --box-shadow: 0 4px 8px rgba(0, 0, 0, 0.2);

  /* Font Sizes */
  --font-size-large: 1.5em;
  --font-size-medium: 1.2em;
  --font-size-small: 1em;
  --font-size-extra-small: 0.9em;

  /* Breakpoints */
  --breakpoint-desktop: 1920px;
  --breakpoint-tablet: 600px;
  --breakpoint-small-mobile: 300px;
}
```
This change allowed use to eliminate redundant code and improve consistency throughout components. 

Another change which was implemented was the merging of scattered css files throughout each component. We found that finding the relevant css files was hard because it was not localised. By consolidating these files into a single, organized stylesheet, we improved the maintainability and discoverability of our styles. Now, all the relevant CSS can be easily accessed in one place, making it simpler to modify, debug, or extend styles as the project evolves. This approach also helped reduce file clutter and ensured that all components follow the same styling conventions.

An example of this is follows:
Previous hierarchy of Header component -
'''
Header
   |___________________ Nav
   |                    |_______________ Link
   |__ anim.js          |___ index.js      |___ index.js
   |__ header.css       |___ nav.css       |___ link.css
   |__ index.js

New hierarchy of Menu component (renamed Header to menu) - 
  Menu
   |___________________ Nav
   |                    |_______________ Link
   |__Styles            |___ index.js      |___ index.js
         |___ menu.css  
   |__ anim.js                   
   |__ index.js
'''

## How Maintainability Was Improved
The primary benefit of using CSS variables is the **reduction of repetition**. Now developers can update varaibles in one place, ensuring consistency across the component. It also makes the intention behind each design desicion clearer, which helps both current and future developers in maintaining the codebase.

This also enables easier **theme management**. Creating a dark mode theme or other branding updates would only require overriding the values in the components, rather than rewriting the styles for each attribute within the component. This flexibility would be particularly useful for offers of customizability within the application in the future.

## Reflection
Our refactor has definitely had immediate improvements on the readability of the styling, and definitely makes it easier for developers to work on new features without the worry of breaking the existing design. Some changes that we think might help this refactor is potentially incorporating a `variables.css` file that encapsulates all of the CSS variables being used throughout the application. That way, changes to the theme of the design only need to be made in one place. As the project grows, this would most likely be the best practice for managing styles in a scalable and maintainable way. By prioritizing a well-structured styling system, we can ensure that Student Toolbox remains user-friendly, visually appealing, and adaptable to future needs and enhancements. 