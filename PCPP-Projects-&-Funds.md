Projects and Fund data is imported from Odyssey (Peace Corps' internal financial management system) on a regular basis. The details of how this import works are fairly complex, but at a high level, here's how things work:

- Approximately once per hour, Odyssey sends the CMS a file that contains a number of details about every project and fund it knows about.
- Using the information in that file, we look through every project and fund and place it in to one of two buckets:
1. If the project or fund is _new_ and has not been seen by the system before, we create an `account` and a `campaign` or `project` entry for the corresponding accounting code.
2. If the project or fund has been _previously seen_, we update a few pieces of financial information, but otherwise discard it.

It's important to remember this simple distinction between the role of Odyssey and the role of the CMS: Odyssey is used primarily to provide _financial information_ to the system, while the CMS is used to provide _content and contextual information_ about the project or fund.

## Accounts, Projects, and Campaigns
Within the CMS, there are three concepts relating to items imported from Odyssey: `Accounts`, `Projects`, and `Campaigns`. Each item has a corresponding `Account`, and depending on the nature of the item also has either a `Project` or `Campaign` associated with it.

The `Account` entry contains information on the _financial status_ of the project or fund, such as the current monetary amount collected, the goal, and the community contribution. _Everything in this entry is overwritten by Odyssey updates_. Only in extreme circumstances should anything in the `account` entry be touched, and it should always be done in coordination with a developer.

The other entry that is automatically created depends on the type of account. PCPP Projects receive an entry in `Projects`, and everything else (eg. Memorial Funds, Country Funds, Sector Funds, etc) receive an entry in `Campaigns`. 

Data within `Projects` and `Campaigns` is _initially populated_ by data from Odyssey, but any changes after the initial population will not be transferred from Odyssey to the CMS. You'll need to make all edits in `Projects` and `Campaigns` within the CMS in order for them to take effect.

## Issues
Campaigns and Projects also may belong to an "Issue". An issue is a broad categorization of themes, for instance, "Agriculture", "Health", or "Education". They don't need to map to specific sectors, however, each project or campaign **must** belong to at least one issue. Issues are primarily used in the sorter to help with project navigation:

![Issue Sorter](images/issue_sorter.png)

### Creating or Editing Issues
To create or edit an Issue, select `Issues` from the CMS main page. You can either click on a issue name, or click "Add Issue" in the upper right to add a new issue.
![Issues](images/issues.png)

## Creating a New PCPP Project
In this example, we'll walk through the steps needed to make a **new** PCPP Project appear on the website.

1. Create the PCPP Project inside Odyssey, using the existing process.
2. Oddysey will provide an update to the CMS within the hour with the new project data.
3. Once this happens, two new entries will appear in the CMS, one in `Accounts` and in either `Projects`.
4. Open the `Projects` page and find it in the list. You can search by Account Number or Project Title in the search bar at the top.

![Projects Page](images/projects.png)

Once you find the relevant project, click on the account number to be taken to the Change Project page:
![Change Project Page](images/change_project.png)

On this page, you'll see a number of fields, many of which are pre-populated by Odyssey:

#### Account Info
![Account Info](images/account_info.png)

- **Account**: Pre-populated from Odyssey, represents the account number of the project
- **Overflow**: The account donations should be sent to once the project's maximum funding is reached. Defaults to the project's sector.
- **Country**: Prepopulated from Odyssey, represents the country the project occurs in.
- **Funded Status**: Shows if the project has been fully funded or can still accept contributions.

#### Volunteer Info
![Volunteer Info](images/volunteer_info.png)
- **Volunteer Name**: Pre-populated from Odyssey, contains the last name and first initial of the Volunteer.
- **Volunteer Home State**: Pre-populated from Odyssey, contains the US State the Volunteer comes from.
- **Volunteer Picture**: Optional photo of the Volunteer. When provided, it will show up next to their name throughout the site. If no picture is provided, an alternate (such as a map of the country they are serving in) is shown. Uploaded images should be **175px by 175px**. For instructions on uploading a photo, see the appendix.
![Volunteer Picture](images/volunteer_picture.png)

#### Media
![Project Media Admin](images/project_media.png)
- **Featured Image**: This is the image that appears at the top of the Project's page. If no picture is provided, a default alternate is shown. Uploaded images should be **1100px wide by 454px tall**. For instructions on uploading a photo, see the appendix.

#### Project Info
![Project Info Page](images/project_info.png)
- **Title**: The title of the project, imported from Odyssey
- **Tagline**: A shorter title, specifically used in areas where the full title may not work well. If the project is featured, this is used as the title on the homepage.
- **Slug**: Automatically generated from the Title, this will be the URL of the project page. It is suggested to not edit this.
- **Description**: The description is automatically imported from Odyssey, and uses a simple editor to provide rich text and imagery. For more on the functionality of the Description field, see "Using Sir Trevor"
- **Abstract**: A shorter version of the description, max of 255 characters.
- **Published**: By default this is "off". Checking the published button makes the project visible on the website.  

Click `Save` and the project will be live on the website, assuming `Published` has been selected.
***

## Creating a New PCPP Campaign
In this example, we'll walk through the steps needed to make a **new** PCPP Campaign appear on the website. A campaign is anything that is _not_ a project. For instance, Country Funds, Sector Funds, and the Peace Corps Fund are all campaigns.

1. Create the PCPP Campaign inside Odyssey, using the existing process.
2. Oddysey will provide an update to the CMS within the hour with the new campaign data.
3. Once this happens, two new entries will appear in the CMS, one in `Accounts` and in either `Campaigns`.
4. Open the `Campaigns` page and find it in the list. You can search by Account Number or Campaign Title in the search bar at the top.

![Campaigns Page](images/campaigns.png)

Once you find the relevant campaign, click on the account number to be taken to the Change Campaign page:
![Change Campaign Page](images/change_campaign.png)

On this page, you'll see a number of fields, many of which are pre-populated by Odyssey:

#### Info
![Campaign Info](images/campaign_info.png)

- **Account**: Pre-populated from Odyssey, represents the account number of the campaign
- **Name**: Prepopulated from Odyssey, represents the name of the campaign.
- **Campaign Type**: Prepopulated from Odyssey, the type of campaign. Can be one of the following:
  + Country - a country fund
  + General - The Peace Corps Fund _or_ the PCPP General/Global Fund
  + Sector - a sector fund
  + Memorial - a memorial fund
  + Other - an other type, for instance Let Girls Learn
- **Country**: If the campaign is associated with a specific country, click the magnifying glass to select the corresponding country. This is pre-populated for Country funds.
- **Icon**: An icon image that can be used to represent the campaign. For instance, this is typically an image of the Volunteer in Memorial Funds. Should be **120px by 120px**. For instructions on uploading a photo, see the appendix.
- **Featured Image**: This is the image that appears at the top of the Campaign's page. If no picture is provided, a default alternate is shown. Uploaded images should be **1100px wide by 454px tall**. For instructions on uploading a photo, see the appendix.

#### Text
![Campaign Text](images/campaign_text.png)
- **Slug**: Automatically generated from the Title, this will be the URL of the campaign page. It is suggested to not edit this.
- **Description**: The description is automatically imported from Odyssey, and uses a simple editor to provide rich text and imagery. For more on the functionality of the Description field, see "Using Sir Trevor"
- **Abstract**: A shorter version of the description, max of 255 characters.
- **Tagline**: A shorter title, specifically used in areas where the full title may not work well.
- **Call**: A Call to action for buttons prompting the user to continue on. For instance, for Let Girls Learn, this is set to "DONATE NOW".
- **Published**: By default this is "off". Checking the published button makes the campaign visible on the website.

Click `Save` and the project will be live on the website, assuming `Published` has been selected.
