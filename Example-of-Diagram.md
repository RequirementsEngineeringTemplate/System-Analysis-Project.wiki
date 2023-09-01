<!-- this is a comment: anything between a "not arrow" and "end arrow" don't show up but exist" -->
<!-- Show how to build a heading and add the headers for the design -->
<!-- the *** = add a horizontal line to split these up -->
# This is an example of a design artifact for wireframes, class diagrams, and to be used for other artifacts. This version is completed for students based on work in class.

***
# Initial Wireframe sketch
Below is a draft sketch of the UI (wireframe mockup) storyboard for the pages between the Homepage and Academic Degree page (with Plan of Study page):

![Wireframe for mobile app conversion](https://github.com/RequirementsEngineeringTemplate/System-Analysis-Project/blob/main/diagrams/wireframe_example.jpg)

## List of essential functions
The essential overall function of the academic and plan of study pages is to allow students to see an overview of the courses within a degree path and describe both the degree paths themselves and the courses.
1. Homepage - Launching Pad to other parts of website based on need. This should prioritize bringing in new students based on feedback from various stakeholder groups which showed that most current students, staff, and alumni use Google to find their needed page (and don't use the homepage much).
2. Academic pages - moved out of landscape view because most phones aren't (and easier to adjust later). Primary purpose is to display a degree, its path, and describe both of those elements.
3. Plan of Study - Displays a more detailed view of the required courses for the degree with credit hours by Semester.

## Changes made to convert functions
**All pages**: Due to screen size limitations a major change for all pages was moving from a dropdown menu selector model to a side hamburger menu (one that expands from a small selection to a larger sub-selection based on a user's choice).

**Academics**: Major change was moving the tab based selection to a dropdown though leaving "Overview" as the default selection. Other change was to change the _Plan of Study_ button to a selection within the aforementioned dropdown menu.

**Plan of Study**: This was a major change all around, as it used to be a simple pdf but (as this would require a download and leaving the app to open) was converted to HTML using a very similar format.

## Pages with items added or removed

1. Homepage
    * Due to the small screen size we only kept the essential so it doesn't seem like we're just shouting at people
2. Academics
    * To make it easier to maintain, the tab based menu was removed and replaced with a dropdown selector.
3. Plan of Study
    * The header was added and menu - consider removing header on this page to make it easier to read. 
    * A button to go back was added to the bottom of the screen.
    * Consider adding print button that calls the original pdf version for better printing

No other items were removed from the initial mockup.

***

<!-- now you'll add your (draft) class diagram here with the sections referenced in class -->