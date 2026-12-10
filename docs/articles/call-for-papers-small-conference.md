---
title: "Someone asked for a feature. So we built it."
meta_description: "An organizer asked whether Cloomba had a call for papers, so we built one. What we decided along the way, and what we kept simple."
section: "Stories"
section_position: 40
position: 10
status: published
generated: from whitetown/cloomba-content — do not edit here, open an issue instead
---

On October 31, 2026, [Simona Aleksandrova](https://www.linkedin.com/in/simona-aleksandrova/) from the [MariaDB Foundation](https://www.linkedin.com/company/mariadb-foundation/) asked whether Cloomba had a call for papers: something like a form where people could submit talk proposals, along with files, for an upcoming event. I had met Simona through the *Organizing and Growing Community Events* session at [PGConf.EU](https://2026.pgconf.eu/).

We didn't have a call for papers yet. I thought about it that day, worked on it the next, and on November 2 I sent her a link to try it.

### How we kept it simple

Building a useful feature that quickly meant making practical decisions about what to include and what to leave out.

**One call per event.** One is simpler. An organizer who needs a call for next year's event clicks **Duplicate**, which copies the title, description, and questions without carrying over old dates or submissions.

**Private files.** Until then, every file uploaded to Cloomba was reachable through a public link. Proposal files are the exception: they have no public URL, and they are downloaded only through the API, by the speaker who sent them and by the community's owners and admins.

**Calls for sponsors, too.** Because the organizer sets the title and the questions, the same form works for a call for sponsors, tier selection included. We didn't need to build anything special for it.

**A check against a real conference.** I compared our fields one by one with the submission form of [FOSDEM PGDay](https://2027.fosdempgday.org/). That caught one gap: our text answers were a single line, which is too short for a talk abstract. We added long answers for calls.

### What an organizer can do with it

A community's owners and admins open a call for one event or for the whole community, set its opening and closing dates, and add the questions they need. Speakers sign in, send one or more proposals, and can edit or withdraw them. Organizers are notified of each one, read it with its files, and mark it accepted or declined, which notifies the speaker. Every setting is described in the [help article](/help/call-for-papers).

### MariaDB Day Brussels

Later that month, the MariaDB Foundation announced the call for [MariaDB Day Brussels 2027](https://cloomba.com/e/mariadb-day-brussels-2027), held on Saturday, January 30, during [FOSDEM](https://fosdem.org/2027/) weekend. Under her [LinkedIn announcement](https://www.linkedin.com/feed/update/urn:li:activity:7530955721778266112/), Simona wrote:

> "Special thanks to Sergey Chehuta for creating the CFP option on Cloomba! We needed it, I asked him if he can do this and the next morning we already had it 🙏 this is how a healthy community works!"

Since then, at least three other organizers have created calls for papers on Cloomba. They are simple, and they are enough for small events.
