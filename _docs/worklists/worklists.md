---
title: Worklists
excerpt: This page provides a comprehensive overview of worklists in Cerb, highlighting
  their functionality as customizable, searchable, pageable, and sortable sets of
  records.
summary: This page provides a comprehensive overview of worklists in Cerb, highlighting
  their functionality as customizable, searchable, pageable, and sortable sets of
  records. Key features include the ability to search and filter records, sort them
  by specific fields, and view detailed information through the peek function. Worklists
  support pagination for managing large sets of data and allow for subtotals to group
  records by similar values. Users can perform bulk updates on selected records, import
  and export data in various formats, and utilize explore mode for sequentially viewing
  record profiles. These features enable efficient data management and streamlined
  workflows within Cerb.
permalink: /docs/worklists/
jumbotron:
  title: Worklists
  tagline: ~
  breadcrumbs:
  - label: Docs &raquo;
    url: /docs/home/
  - label: Workspaces &raquo;
    url: /docs/workspaces/
---

A **worklist** is a [searchable](#search), [pageable](#pagination), [sortable](#sorting), and customizable set of [records](/docs/records/) displayed using rows and columns.

Each row of a worklist is a matching record, and each column is a particular [field](/docs/records/#fields) from that record. The displayed columns can be customized for each worklist based on your needs.

<div class="cerb-screenshot">
<img src="/assets/images/docs/using-cerb/workspaces/worklist.png" class="screenshot">
</div>

By saving a worklist, you'll always have an up-to-date view of matching records without wasting any time searching.

For instance, a worklist can display new customer messages that need a response, client organizations in a specific industry, tasks that are overdue, etc.

* TOC
{:toc}

<p class="youtube-video-container"><iframe width="1280" height="720" src="https://www.youtube.com/embed/cWF2lkmnAYU" title="Adding sparkline trend columns to Cerb worklists" frameBorder="0"  allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowFullScreen></iframe></p>

# Controls

Every worklist carries the same set of controls. Only the last two are labeled with text; the rest
are identified by their icon alone.

| Icon | What it does |
|------|--------------|
| <span style="display:inline-block;width:1.3em;height:1.3em;vertical-align:middle;"><svg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 24 24' fill='none' stroke='currentColor' stroke-width='2' stroke-linecap='round' stroke-linejoin='round'><path d='M15 3h6v6'/><path d='M10 14 21 3'/><path d='M18 13v6a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2V8a2 2 0 0 1 2-2h6'/></svg></span> | Hovering a row shows this icon. It opens that record's [card](/docs/cards/) -- see [Peek](#peek) |
| <span style="display:inline-block;width:1.3em;height:1.3em;vertical-align:middle;"><svg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 24 24' fill='none' stroke='currentColor' stroke-width='2' stroke-linecap='round' stroke-linejoin='round'><path stroke='none' fill='currentColor' fill-rule='evenodd' d='M2 12A10 10 0 1 0 22 12A10 10 0 1 0 2 12ZM10.5 6 13.5 6 13.5 10.5 18 10.5 18 13.5 13.5 13.5 13.5 18 10.5 18 10.5 13.5 6 13.5 6 10.5 10.5 10.5Z'/></svg></span> | Add a new record to the worklist |
| <span style="display:inline-block;width:1.3em;height:1.3em;vertical-align:middle;"><svg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 24 24' fill='none' stroke='currentColor' stroke-width='2' stroke-linecap='round' stroke-linejoin='round'><g stroke-width='3'><circle cx='11' cy='11' r='6'/><path d='m21 21-4.35-4.35'/></g></svg></span> | Filter the worklist with a [search query](#search) |
| <span style="display:inline-block;width:1.3em;height:1.3em;vertical-align:middle;"><svg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 24 24' fill='none' stroke='currentColor' stroke-width='2' stroke-linecap='round' stroke-linejoin='round'><path fill='currentColor' fill-rule='evenodd' d='M19.93 10.96L21.42 10.76Q21.91 10.7 21.91 11.2L21.91 12.8Q21.91 13.3 21.42 13.24L19.93 13.04 19.44 12.98A7.5 7.5 0 0 1 17.95 16.57L18.35 16.87 19.54 17.78Q19.93 18.09 19.58 18.44L18.44 19.58Q18.09 19.93 17.78 19.54L16.87 18.35 16.57 17.95A7.5 7.5 0 0 1 12.98 19.44L13.04 19.93 13.24 21.42Q13.3 21.91 12.8 21.91L11.2 21.91Q10.7 21.91 10.76 21.42L10.96 19.93 11.02 19.44A7.5 7.5 0 0 1 7.43 17.95L7.13 18.35 6.22 19.54Q5.91 19.93 5.56 19.58L4.42 18.44Q4.07 18.09 4.46 17.78L5.65 16.87 6.05 16.57A7.5 7.5 0 0 1 4.56 12.98L4.07 13.04 2.58 13.24Q2.09 13.3 2.09 12.8L2.09 11.2Q2.09 10.7 2.58 10.76L4.07 10.96 4.56 11.02A7.5 7.5 0 0 1 6.05 7.43L5.65 7.13 4.46 6.22Q4.07 5.91 4.42 5.56L5.56 4.42Q5.91 4.07 6.22 4.46L7.13 5.65 7.43 6.05A7.5 7.5 0 0 1 11.02 4.56L10.96 4.07 10.76 2.58Q10.7 2.09 11.2 2.09L12.8 2.09Q13.3 2.09 13.24 2.58L13.04 4.07 12.98 4.56A7.5 7.5 0 0 1 16.57 6.05L16.87 5.65 17.78 4.46Q18.09 4.07 18.44 4.42L19.58 5.56Q19.93 5.91 19.54 6.22L18.35 7.13 17.95 7.43A7.5 7.5 0 0 1 19.44 11.02L19.93 10.96ZM6.5 12A5.5 5.5 0 1 0 17.5 12A5.5 5.5 0 1 0 6.5 12Z'/></svg></span> | Configure the worklist |
| <span style="display:inline-block;width:1.3em;height:1.3em;vertical-align:middle;"><svg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 24 24' fill='none' stroke='currentColor' stroke-width='2' stroke-linecap='round' stroke-linejoin='round'><line x1='3' y1='21' x2='3' y2='17'/><line x1='7.5' y1='21' x2='7.5' y2='14'/><line x1='12' y1='21' x2='12' y2='11'/><line x1='16.5' y1='21' x2='16.5' y2='8'/><line x1='21' y1='21' x2='21' y2='5'/></svg></span> | Toggle the [subtotals](#subtotals) sidebar |
| <span style="display:inline-block;width:1.3em;height:1.3em;vertical-align:middle;"><svg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 24 24' fill='none' stroke='currentColor' stroke-width='2' stroke-linecap='round' stroke-linejoin='round'><path stroke-width='1.5' d='M15 2H6a2 2 0 0 0-2 2v16a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2V7z'/><path stroke-width='1.5' d='M14 2v4a2 2 0 0 0 2 2h4'/><polygon fill='currentColor' stroke-width='1' points='17 14 9 14 9 12 5 15 9 18 9 16 17 16'/></svg></span> | [Import](#importexport) records from a CSV or JSONL file, as a background queue job |
| <span style="display:inline-block;width:1.3em;height:1.3em;vertical-align:middle;"><svg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 24 24' fill='none' stroke='currentColor' stroke-width='2' stroke-linecap='round' stroke-linejoin='round'><path stroke-width='1.5' d='M15 2H6a2 2 0 0 0-2 2v16a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2V7z'/><path stroke-width='1.5' d='M14 2v4a2 2 0 0 0 2 2h4'/><polygon fill='currentColor' stroke-width='1' points='7 14 15 14 15 12 19 15 15 18 15 16 7 16'/></svg></span> | [Export](#importexport) records to CSV, XML, JSON or JSONL, as a background queue job. You can close the browser and you'll be notified when the file is ready |
| <span style="display:inline-block;width:1.3em;height:1.3em;vertical-align:middle;"><svg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 24 24' fill='none' stroke='currentColor' stroke-width='2' stroke-linecap='round' stroke-linejoin='round'><polygon fill='currentColor' stroke='none' points='15 5 15 12 18 12 12 19 6 12 9 12 9 5'/></svg></span> | Jump to the actions at the bottom of the worklist |
| <span style="display:inline-block;width:1.3em;height:1.3em;vertical-align:middle;"><svg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 24 24' fill='none' stroke='currentColor' stroke-width='2' stroke-linecap='round' stroke-linejoin='round'><path d='M21 12a9 9 0 0 1-15 6.7L3 16'/><path d='M3 12a9 9 0 0 1 15-6.7L21 8'/><polyline points='21 3 21 8 16 8'/><polyline points='3 21 3 16 8 16'/></svg></span> | Refresh the worklist |
| <span style="display:inline-block;width:1.3em;height:1.3em;vertical-align:middle;"><svg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 24 24' fill='none' stroke='currentColor' stroke-width='2' stroke-linecap='round' stroke-linejoin='round'><rect width='18' height='18' x='3' y='3' rx='2'/></svg></span> | Select or deselect every record on the current page |
| <span style="display:inline-block;width:1.3em;height:1.3em;vertical-align:middle;"><svg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 24 24' fill='none' stroke='currentColor' stroke-width='2' stroke-linecap='round' stroke-linejoin='round'><circle cx='12' cy='12' r='10'/><polygon stroke-width='1' points='16.24 7.76 14.12 14.12 7.76 16.24 9.88 9.88'/><circle fill='currentColor' stroke='none' cx='12' cy='12' r='1.5'/></svg></span> | **Explore** -- view each record's profile fullscreen, with next and previous navigation and a shareable link. See [Explore Mode](#explore-mode) |
| <span style="display:inline-block;width:1.3em;height:1.3em;vertical-align:middle;"><svg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 24 24' fill='none' stroke='currentColor' stroke-width='2' stroke-linecap='round' stroke-linejoin='round'><path d='M20 20a2 2 0 0 0 2-2V8a2 2 0 0 0-2-2h-7.9a2 2 0 0 1-1.69-.9L9.6 3.9A2 2 0 0 0 7.93 3H4a2 2 0 0 0-2 2v13a2 2 0 0 0 2 2z'/></svg></span> | **Bulk Update** -- change field values on many selected records at once, as a background queue job. See [Bulk Update](#bulk-update) |

# Search

The most useful feature of worklists is their ability to pull out interesting sets of records from your data using [search queries](/docs/search/).

For instance, you can build a worklist of email messages sent by organizations in the health care industry who have an enterprise SLA and also have at least one female contact whose name starts with the letter 'M'.

A worklist remembers its query per worker, so the filter you leave on it is the filter you come back to -- across sessions, and including on a page you reached from a link that carried a query. If a worklist shows fewer records than you expect, check for a filter chip above it, and check that the quick search box is empty: a query typed but not applied still sits there waiting.

<div class="cerb-screenshot">
<img src="/assets/images/docs/using-cerb/workspaces/deep_search.png" class="screenshot">
</div>

# Columns

Click the gear icon on a worklist to choose which columns are visible.

This is a searchable menu of available fields, segmented by [custom fieldset](/docs/records/types/custom_fieldset/), with icons hinting at each field's data type. Selecting a field dims it in the menu but leaves it in place, and the selected fields reorder in a single sortable column.

Start typing to filter. Filtering flattens the fieldset groups into a single list of matching fields, so the groups reappear when the filter is cleared.

### Sparkline columns

Several record types offer a **sparklines** column -- a mini-chart of recent activity per row, with a `2h`/`1d`/`30d` range toggle in the column header.

These load asynchronously, per page, and only when the column is actually visible, so they cost nothing on worklists where you haven't enabled them.

|---
| Record type | Column | Shows
|-|-|-
| [Automation](/docs/records/types/automation/) | Usage | Runs, errors, duration
| [Automation event](/docs/records/types/automation_event/) | Usage | Runs, errors, duration
| Bot behavior | Usage | Runs, duration
| [Mailbox](/docs/records/types/mailbox/) | Usage | Messages received, errors
| [Mail routing rule](/docs/records/types/mail_routing_rule/) | Usage | Rule matches
| [Mail transport](/docs/records/types/mail_transport/) | Usage | Deliveries, failures
| [Queue](/docs/records/types/queue/) | Activity | Done, failed, open
| [Search index](/docs/records/types/search_index/) | Records | Indexed record count
| [Service token](/docs/records/types/service_token/) | Usage | Authentications
| [Snippet](/docs/records/types/snippet/) | Usage | Uses
| [Webhook listener](/docs/records/types/webhook_listener/) | Usage | Invocations
| [Metric](/docs/records/types/metric/) | Dataset | Min, max, average, sum, count

The Metric 'Dataset' column adapts to counters versus gauges, so each metric is charted the way it's meant to be read.

Because these are backed by [metrics](/docs/metrics/), each one also brings a matching quick search filter. See [parameterized metrics filters](/docs/search/#parameterized-metrics-filters).

### Distribution bar columns

A **distribution bar** column shows how a row's related records are split between states as a single horizontal stacked bar -- for instance, a [task project](/docs/records/types/task_project/) worklist can show its tasks divided between done, stashed, todo, and in-progress.

# Sorting

In conjunction with filtering, **sorting** highlights the records of most interest by ordering a worklist by a particular field.

For example, you may be interested in the oldest messages in a list, or the opportunities with the highest potential value.

You can click on the column label to toggle sorting between ascending and descending order.

<div class="cerb-screenshot">
<img src="/assets/images/docs/using-cerb/workspaces/sorting.png" class="screenshot">
</div>

# Peek

When records are displayed in a worklist, you can hover over any row and click the **peek** icon to open its [card](/docs/cards/) without leaving the list.

<div class="cerb-screenshot">
<img src="/assets/images/docs/worklists/peek-icon.png" class="screenshot">
</div>

# Pagination

When a worklist has many results, it's automatically divided into smaller chunks called **pages**.

You can navigate through the pages using **Next** and **Prev** links, or quickly jump to the first or last page.

<div class="cerb-screenshot">
<img src="/assets/images/docs/using-cerb/workspaces/paging.png" class="screenshot">
</div>

# Subtotals

Another useful feature in Cerb is the ability to **subtotal** worklists by grouping records with similar values for a given field.

Perhaps you want to subtotal organizations by country, email conversations by group, tasks by owner, etc.

<div class="cerb-screenshot">
<img src="/assets/images/docs/using-cerb/workspaces/subtotals.png" class="screenshot">
</div>

Once you've subtotaled a list, you can click on a particular category to automatically add a new filter to the worklist.

# Bulk Update

You can perform actions on an entire worklist, on selected records, or on a random sample of matching records of any size.

For instance, when looking at a long list of indistinguishable leads that need a followup, you can bulk assign a random set of 25 records to yourself.

You can also use random samples to run A/B tests.

<div class="cerb-screenshot">
<img src="/assets/images/docs/using-cerb/workspaces/bulk.png" class="screenshot">
</div>

Bulk updates run as parallel background [queue jobs](/docs/records/types/queue_job/) rather than blocking the browser. When an update starts, the queue job progress monitor popup opens. If you close your browser or navigate away, the job continues in the background and you'll receive a notification when it completes.

Bulk commenting is also available from the **Bulk Update** popup on every record type that supports [comments](/docs/records/types/comment/) (tickets, tasks, organizations, opportunities, time tracking, domains, servers, calls). On a worklist of comments, the popup also offers bulk delete.

The popup can also be extended with actions of your own. An [automation](/docs/automations/) on the [`record.bulkUpdate`](/docs/automations/triggers/record.bulkUpdate/) trigger runs for each batch of selected records, and can prompt for whatever it needs before the job starts.

# Import/Export

Once you have a worklist filtered the way you want it, you can **export** data in CSV (comma-separated), JSON, JSONL, or XML formats.  You also aren't limited to the fields displayed by the worklist; you can choose any fields, including those from related records.

Similarly, you can also **import** records on most worklists in CSV or JSONL format.  You'll be given the opportunity to map columns in your import file to record fields.

<div class="cerb-screenshot">
<img src="/assets/images/docs/using-cerb/workspaces/export.png" class="screenshot">
</div>

Worklist imports and exports run as parallel background [queue jobs](/docs/records/types/queue_job/) rather than blocking the request. On completion, exported chunks are sorted and saved as a single file attachment linked to the job -- workers can close their browser and the export will continue in the background. They will receive a notification when the file is ready.

# Explore Mode

When you need to view the [profile](/docs/profiles/) page of each matching [record](/docs/records/) in sequence, click the **explore** button below a worklist.  This will create a consistent snapshot of the worklist at the current point-in-time and allow you to navigate through it.  You can even send an explore set to another worker using its permalink.

You can use the `[` and `]` keyboard shortcuts to navigate backward and forward through the list, respectively.

<div class="cerb-screenshot">
<img src="/assets/images/docs/using-cerb/workspaces/explore.png" class="screenshot">
</div>
