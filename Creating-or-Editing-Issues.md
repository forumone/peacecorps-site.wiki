To create or edit an Issue, select `Issues` from the CMS main page. You can either click on a issue name, or click "Add Issue" in the upper right to add a new issue.
![Issues](images/issues.png)

Clicking on an issue will bring you to the "Change Issue" page. As you can see in this example, we're editing the "Health" issue, which contains two underlying Peace Corps sectors - the "Health and HIV/AIDS" sector and the "Stomping out Malaria in Africa" sector.

![Change Issue](images/change_issue.png)

You can provide a number of information items:

- **Name**: The name of the Issue
- **Icon**: An SVG vector file for an icon to represent the issue. Here's an example of the code in the file used for Health (health.svg):
```

<?xml version="1.0" encoding="UTF-8" standalone="no"?>
<svg width="80px" height="80px" viewBox="-11 -14 80 80" version="1.1" xmlns="http://www.w3.org/2000/svg" xmlns:xlink="http://www.w3.org/1999/xlink" xmlns:sketch="http://www.bohemiancoding.com/sketch/ns">
    <!-- Generator: Sketch 3.2.1 (9977) - http://www.bohemiancoding.com/sketch -->
    <title>icon-health</title>
    <desc>Created with Sketch.</desc>
    <defs></defs>
    <g id="Page-1" stroke="none" stroke-width="1" fill="none" fill-rule="evenodd" sketch:type="MSPage">
        <g id="icon-health" sketch:type="MSLayerGroup" fill="#FFFFFF">
            <path d="M29,51.1 C39,51.1 57.8,30.7 57.8,16.1 C57.8,1.5 40.4,-5.3 29,8.1 C17.7,-5.3 0.2,1.5 0.2,16.1 C0.3,30.7 19,51.1 29,51.1 L29,51.1 Z" id="Shape" sketch:type="MSShapeGroup"></path>
        </g>
    </g>
</svg>
```
- **Icon Background**: The _background_ image that should be used behind the SVG icon. This should be 237px by 237px. When used together with the Icon SVG, it will render on the site like this:

![Issue Icon](images/issue_icon.png) 

- **Campaigns**: An assortment of Sectors to associate with this Issue. Items on the left represent all potential Sectors that could be potentially associated, items on the right represent those that are chosen. You can select a sector and use the left/right arrow icons in the middle to move between the two.