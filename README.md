# Israel Handball Association website: QA project

The second project in my software testing course was to pick a real, live website and test it the way a QA team would. Four of us did it together: Ashraf Atshy, Yosef Kheir, Shai Vaknin and Riaan Halabi. We picked [handballisr.co.il](http://www.handballisr.co.il), the official site of the Israel Handball Association.

It's a good site to test. Players, coaches, referees, club staff, parents and fans all use it to find leagues, fixtures, national teams, news, rules and forms, and it's in Hebrew, right to left. It also turned out to have plenty of problems.

The course asked for four things: a test plan with a site map, a filled-in checklist, bug documentation, and a summary report (STR). All of them are in [deliverables/](deliverables).

## 1. Test plan and site map

We started by mapping the site: 11 sections on the top level and 12 sub-pages under them, about 23 pages in total. Every page on the map is something to test, and every line between two pages is a navigation path that has to work.

<p align="center"><img src="screenshots/site-map.png" alt="Site map" width="70%"></p>

The [test plan](deliverables/Test%20Plan%20(STP).docx) says what we test and what we don't. We tested everything a normal visitor can reach: navigation, internal and external links, how content is shown, the search box, the contact form, the officials' login screen (only how it looks and validates, since we had no account), different screen sizes, printing and basic accessibility. We did not test the server, the database, load, security, or whether the data itself is correct. We were testing the site, not the association's results.

Environment: Windows 11, the current Chrome, Edge and Firefox, desktop at 1920x1080 and 1366x768, and mobile sizes 390x844 and 360x740 in DevTools.

<p align="center">
  <img src="screenshots/test-plan-cover.png" alt="Test plan cover" width="45%">
  <img src="screenshots/test-plan-goals.png" alt="Test plan goals and site map" width="45%">
</p>

## 2. Checklist

The [checklist](deliverables/QA%20Checklist.xlsm) has 66 checks split into usability, GUI, compatibility and accessibility. Each one has an ID (CHK-001 and on), a status, and when it failed, a note saying what happened, a bug ID, a severity and the page where we found it.

Final result: **32 passed, 24 failed, 10 not applicable.** The 10 N/A are mostly form checks (radio buttons, numeric fields, wildcards) that don't apply because the site barely has forms.

<p align="center"><img src="screenshots/checklist-1.png" alt="Checklist, first part" width="100%"></p>
<p align="center"><img src="screenshots/checklist-2.png" alt="Checklist, links and navigation" width="100%"></p>

The Insights sheet turns the table into charts, so you can see at a glance where the problems are:

<p align="center"><img src="screenshots/checklist-dashboard.png" alt="Checklist dashboard" width="85%"></p>

## 3. Bugs

Every failed check became a bug, WEB-6 to WEB-29, 24 in total: 2 high, 11 medium, 11 low. We logged them in Jira, in a project called WebsiteQATest. Each ticket has a short title, a description of what we saw, a priority, and for 21 of the 24 a screenshot of the problem attached.

<p align="center"><img src="screenshots/jira/backlog.png" alt="Jira backlog with all 24 bugs" width="70%"></p>

A few of them:

- **WEB-19 (High):** when the browser window gets narrower the layout breaks and some menu items just disappear. The "Project 2024" page becomes unreachable, and there is no other way to get to it.
- **WEB-25 (High):** the site has no accessibility menu or toolbar at all.
- **WEB-13:** the "Men's national team" link in the footer opens an empty page. Other links lead to a 404 (WEB-21).
- **WEB-14, WEB-17:** links in the History and Leagues pages are black, so they look like plain text.
- **WEB-15, WEB-20, WEB-26:** printing is broken. Text is cut off or overlaps, link URLs print as raw text, and table headers don't repeat on the next page.
- **WEB-27:** on the officials' login page the box is stuck in the corner, the Reset button looks the same as Login, and the logo links back to the login page instead of the site.
- **WEB-18:** the contact form accepts text with no length limit.
- **WEB-28:** the ROZENBLATT logo in the footer opens an external site in the same tab, so the visitor leaves the association's site.

20 of the 24 bugs are usability problems. Most of the site works, but it's annoying to use in a lot of small ways.

### Some tickets and the screenshots attached to them

**WEB-19, High.** The one bug that blocks a whole page. No screenshot here, since you have to resize the window to see it, so the steps are in the description.

<p align="center"><img src="screenshots/jira/WEB-19-ticket.png" alt="WEB-19 in Jira" width="60%"></p>

**WEB-13, Medium.** The footer link the arrow points to ("Men's national team") opens an empty page.

<p align="center"><img src="screenshots/jira/WEB-13-ticket.png" alt="WEB-13 in Jira" width="60%"></p>
<p align="center"><img src="screenshots/jira/WEB-13-evidence.png" alt="WEB-13 footer link" width="80%"></p>

**WEB-21, Medium.** The game links on the national team page (World Championship qualifiers) lead to a 404.

<p align="center">
  <img src="screenshots/jira/WEB-21-evidence-link.png" alt="WEB-21 the link" width="49%">
  <img src="screenshots/jira/WEB-21-evidence-404.png" alt="WEB-21 the 404 page" width="49%">
</p>

**WEB-12, Medium.** On the News page the box around the article is too small, so part of the text only shows up after you change the window size.

<p align="center"><img src="screenshots/jira/WEB-12-ticket.png" alt="WEB-12 in Jira" width="60%"></p>
<p align="center"><img src="screenshots/jira/WEB-12-evidence.png" alt="WEB-12 news page" width="65%"></p>

**WEB-27, Low.** The officials' login box sits in the top right corner of an empty page.

<p align="center"><img src="screenshots/jira/WEB-27-ticket.png" alt="WEB-27 in Jira" width="60%"></p>
<p align="center"><img src="screenshots/jira/WEB-27-evidence.png" alt="WEB-27 login page" width="80%"></p>

**WEB-26, Low** and **WEB-16, Medium.** A printed fixtures table with the raw link URLs printed inside the cells, and a table of fitness test results that was put on the site as an image, so it's blurry and a screen reader can't read it.

<p align="center">
  <img src="screenshots/jira/WEB-26-evidence.png" alt="WEB-26 printed table" width="45%">
  <img src="screenshots/jira/WEB-16-evidence.png" alt="WEB-16 text inside an image" width="53%">
</p>

**WEB-8, Low.** Hapoel Ashdod has a real logo (left, from a Google search), but on the clubs page the site shows the association's generic logo for it and for several other clubs.

<p align="center">
  <img src="screenshots/jira/WEB-8-evidence-real-logo.png" alt="WEB-8 the club's real logo" width="30%">
  <img src="screenshots/jira/WEB-8-evidence-site.png" alt="WEB-8 the clubs page" width="45%">
</p>

## 4. Summary report (STR)

The [STR](deliverables/Test%20Summary%20Report%20(STR).pptx) is the presentation we gave at the end. It covers what we tested, how the rounds went, the results, and our decision.

<p align="center">
  <img src="screenshots/str-slide-1.png" alt="STR cover" width="49%">
  <img src="screenshots/str-slide-4.png" alt="Test rounds" width="49%">
</p>
<p align="center">
  <img src="screenshots/str-slide-6.png" alt="Execution results" width="49%">
  <img src="screenshots/str-slide-7.png" alt="Bugs by severity" width="49%">
</p>
<p align="center">
  <img src="screenshots/str-slide-8.png" alt="Bugs by category" width="49%">
  <img src="screenshots/str-slide-13.png" alt="QA verdict" width="49%">
</p>

We also compared the site with others to show what's missing. Sport5 has a league table you can filter, and the association's table is static. The ONE sports site has an accessibility toolbar, and the association's site has nothing.

<p align="center">
  <img src="screenshots/str-slide-11.png" alt="Static vs interactive table" width="49%">
  <img src="screenshots/str-slide-12.png" alt="Accessibility comparison" width="49%">
</p>

**Our verdict was NO-GO.** Before we'd sign off, the two high bugs (WEB-25 and WEB-19) have to be fixed, and then all 24 failed checks should be run again as a regression round.

## What's in this repo

```
deliverables/
  Test Plan (STP).docx                 test plan (Hebrew)
  Site Map.png                         site map
  QA Checklist.xlsm                    66 checks with results, bugs and charts
  Test Summary Report (STR).pptx       final presentation (Hebrew)
screenshots/                           images used in this page
screenshots/jira/                      the Jira backlog, tickets and their attached screenshots
```

## Tools

Jira for the bugs, Excel for the checklist and charts, Chrome DevTools for screen sizes and the console, Word and PowerPoint for the plan and the report.
