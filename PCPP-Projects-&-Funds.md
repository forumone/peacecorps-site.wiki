Projects and Fund data is imported from Odyssey (Peace Corps' internal financial management system) on a regular basis. The details of how this import works are fairly complex, but at a high level, here's how things work:

- Approximately once per hour, Odyssey sends the CMS a file that contains a number of details about every project and fund it knows about.
- Using the information in that file, we look through every project and fund and place it in to one of two buckets:
1. If the project or fund is _new_ and has not been seen by the system before, we create an `account` and a `campaign` or `project` entry for the corresponding accounting code.
2. If the project or fund has been _previously seen_, we update a few pieces of financial information, but otherwise discard it.

It's important to remember this simple distinction between the role of Odyssey and the role of the CMS: Odyssey is used primarily to provide _financial information_ to the system, while the CMS is used to provide _content and contextual information_ about the project or fund.

## Creating a New PCPP Project or Fund
In this example, we'll walk through the steps needed to make a **new** PCPP Project or Fund appear on the website.

1. Create the PCPP Project or Fund inside Odyssey, using the existing process.
2. Oddysey will provide an update to the CMS within the hour with the new project or fund data.
3. Once this happens, two new entries will appear in the CMS, one in `Accounts` and one in either `Projects` or `Campaigns`. This is explained in detail below:

### Accounts, Projects, and Campaigns
Under `Accounts`, a new line item will be created for the specific code of the project or fund:
![Account Entry](images/account.png)

The `Account` entry contains information on the _financial status_ of the project or fund, such as the current monetary amount collected, the goal, and the community contribution. _Everything in this entry is overwritten by Odyssey updates_. Only in extreme circumstances should anything in the `account` entry be touched, and it should always be done in coordination with a developer.

The other entry that is automatically created depends on the type of account. PCPP Projects receive an entry in `Projects`, and everything else (eg. Memorial Funds, Country Funds, Sector Funds, etc) receive an entry in `Campaigns`. 

Data within `Projects` and `Campaigns` is _initially populated_ by data from Odyssey, but any changes after the initial population will not be transferred from Odyssey to the CMS. You'll need to make all edits in `Projects` and `Campaigns` within the CMS in order for them to take effect.

4a. If the newly imported item is a `Project, you'll need to open the `Projects` page and find it in the list. You can search by Account Number or Project Title in the search bar at the top.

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

**Volunteer Info**
- `Volunteer Name` prepopulated from Odyssey, contains the last name and first initial of the Volunteer