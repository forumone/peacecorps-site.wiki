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

See [Creating or Editing Issues](https://github.com/18F/peacecorps-site/wiki/Creating-or-Editing-Issues) for more information on Issue management.