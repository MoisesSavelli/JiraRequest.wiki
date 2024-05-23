## Overview

The [jiraAdjustQaTickets.js](https://github.com/MoisesSavelli/JiraRequest/blob/main/jiraAdjustQaTickets.js) script is designed to streamline the process of linking test cases to development tickets in Jira. It processes QA tickets, identifies related development tickets, and establishes the necessary relationships between test cases and development tickets, ensuring that all test cases are appropriately linked under the "is tested by" relationship.

## Prerequisites

Before running the script, ensure that you have the following:

1. Node.js installed on your system.
2. A `.env` file with the following variables set:
   - `JIRA_BASE_URL`: The base URL of your Jira instance.
   - `JIRA_USERNAME`: Your Jira username.
   - `JIRA_API_TOKEN`: Your Jira API token.
3. A JSON file named `jiraIssues.json` containing Jira issues data.
(This `jiraIssues.json` can be obtained by running [jiraRequest.js](https://github.com/MoisesSavelli/JiraRequest/blob/main/jiraRequest.js) file)

## Script Details

### Modules Required:
- `fs`: For file system operations.
- `xlsx`: For handling Excel files.
- `axios`: For making HTTP requests.
- `dotenv`: For loading environment variables from a `.env` file.
- `child_process`: For executing another script.

### Functions

1. **getQaTickets(issues, maxProcess)**
   - Filters and returns QA tickets from the provided issues.
   - Iterate through them looking for any test case relationship.
   - Limits the number of QA tickets to process based on the `maxProcess` parameter.
      - If the parameter `maxProcess` is minor or equal to zero (0) it will not be limited, will find everything in the system.

2. **getRelatedDevTicket(qaTicket)**
   - Identifies and returns development tickets of type 'Story' related to the given QA ticket.

3. **getTestCases(qaTicket)**
   - Retrieves test cases linked to the given QA ticket.

4. **isLinkAlreadyExists(testCaseKey, devTicketKey, jiraIssues)**
   - Checks if a link already exists between a test case and a development ticket.
   - Searches for the test case in the provided Jira issues and checks its `issuelinks`.

5. **linkTestCaseToDevTicket(testCaseKey, devTicketKey)**
   - Creates a link between a test case and a development ticket using the Jira API.
   - Sets the link type to "is tested by".

6. **processQaTickets(qaTickets)**
   - Processes a list of QA tickets, linking test cases to development tickets.
   - Maintains lists for manual review and created relations.
   - Links each test case to the appropriate development ticket if not already linked.

7. **saveManualReviewList(manualReviewList)**
   - Saves the manual review list to an Excel file named `ManualReviewList.xlsx`.
     (A manual review is, for example, when we have a QA Ticket that is related to more than one user story.)

8. **saveRelationList(relationList)**
   - Saves the relation list to an Excel file named `RelationList.xlsx`.
     (We save the relationship we made in this Excel file for future reference on what was changed.)

9. **executeScript(scriptPath)**
   - Executes another JavaScript file (`jiraRequest.js`) using `child_process.exec`. It's to get the list of Issues in jira updated.

10. **main()**
    - Main function that orchestrates the entire process.
    - Sets the maximum number of QA tickets to process (`MAX_PROCESS`).
    - Retrieves and processes QA tickets.
    - Saves the manual review and relation lists.
    - Executes the `jiraRequest.js` script upon completion.

### Execution

To run the script, execute the following command in your terminal:
```bash
node jiraAdjustQaTickets.js
```

## Sample .env File

```bash
JIRA_BASE_URL=https://your-jira-instance.atlassian.net
JIRA_USERNAME=your-username
JIRA_API_TOKEN=your-api-token
```

## Workflow

1. **Initialize Environment**: Load environment variables from `.env`.
2. **Read Jira Data:** Load and parse the `jiraIssues.json` file.
3. **Filter QA Tickets:** Retrieve QA tickets, limiting the number based on `MAX_PROCESS`.
4. **Process QA Tickets:**
    - For each QA ticket, identify related development tickets.
    - For each development ticket, retrieve linked test cases.
    - Check for existing links between test cases and development tickets.
    - Create links where necessary.
5. **Save Results:** Save manual review and relation lists to Excel files.
6. **Execute Post-Processing:** Run jiraRequest.js for any additional processing.
