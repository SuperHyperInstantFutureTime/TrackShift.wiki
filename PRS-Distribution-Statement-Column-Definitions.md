### Record Number

The row number of the Performance data within this Statement. 

### CAE Number

The PRS Membership Number. Also known as an IPI. An IPI/CAE number is an international identification number assigned to songwriters and publishers to uniquely identify rights holders. The CAE system was replaced by the IPI system in 2001. These are typically 9-11-digit numbers and are assigned when a songwriter [affiliates](https://support.tunecore.com/hc/en-us/articles/115006503067) with a PRO. IPI/CAEs are often confused with PRO account numbers, so it is important to double-check that you are providing the correct number. 

IPI stands for _Interested Parties Information_

CAE stands for _Composer, Author, and Publisher_ (from the French _éditrice_)

### Rights Type

e.g. 'P' for Publishing. 
There are two types of copyright in music. Publishing (P) and Master (M)

### Distribution (posted)

The distribution period that the data was collected for. The earnings in each Statement are not all generated in the reporting period, but they were collected together by PRS on behalf of the user within this period. 

Distribution statements occur quarterly in April, July, October and December. 

The number in this row has a year (Y), month (M), and an iteration (I). 

YYYYMMI = 2020041 = The 1st April 2020 distribution. 

In some cases there are two distributions. e.g. Online royalties only. If this occurred in April 2020 then the **Distribution (posted)** would be 2020042.

### Usage Narrative

A text string that gives us detail on the source of the revenue. When paired with **Usage Summary**, this tells us where and how the tune was used.

e.g. _Alliance Deezer France Limited Download / On Demand Streaming Service Single_

tells us that the revenue came from a stream (streamed on demand and temporarily downloaded for that purpose) of the single tune on Deezer France.

e.g. _German (GEMA) General & Broadcasting_

tells is that the revenue came from a television broadcast in Germany. If the same programme was streamed on demand, the narrative would appear as _German (GEMA) Online_


### Usage Summary

One of a selection of categories that describes how a tune was used in order to generate the revenue for the row. 

e.g. Online, Overseas, Music Supply Services, Radio, Television.

Complete list and definitions TBD.

### Un-Notified Flag

Yet to see anything here. TBC.

### Work Title

The title of the tune as registered with PRS. e.g. _Dead Beat_

### Amount (performance revenue)

Amount earned for the Performance of the <work title> detailed in this row. Given in £ for GBP. Often fractions of pence e.g. _0.0224_

Note: The amount here has no currency, but it is assumed that it is the currency which the user gets paid in since the total of this column matches with the amount that hits the user's bank account.

### Share

Percentage of the Work owned by the recipient of the Amount detailed in this row.

The **Amount** is given to the **User** for this **Share** of the **Work**.

e.g. if the Amount is £1.00 for a 50% Share, then the total earned from that Usage would be £2.00, and the other £1.00 would appear on the royalty statement of whoever owns the other 50%. 

### Perf Start Date

DD/MM/YYYY

When the performance took place. 

For a gig, this would be the date of the gig. 
For a television usage, it would be the date of the broadcast. 
For online streaming, e.g. Spotify, it would be the start of the reporting period.

### Perf Close Date

DD/MM/YYYY

When the performance ended.

For a gig this would be the same as the start date. 
For a television usage it would be the same as the start date (maybe unless the programme started before midnight and ended after)
For online streaming it would the the close of the reporting period. 

### Prod Header

Some more detail about the usage. I believe that the title of this column comes from 'Production Header' as, when the **Usage Summary** is _Television_, you get a programme title. 

e.g. _Harry and Meghan: A Love Story_

When the **Usage Summary** is _Overseas_, you get some kind of programmer data which may be a result of Overseas production header data being organised differently.

e.g. _Netflix (2-4T18)_

### Broadcast Region

Combined with the **Prod Header**, this gives us information about the region and channel that the broadcast was consumed on. 

e.g. _BBC Lifestyle Africa, BBC1 Network, TV3 Denmark, Channel 5, Channel 5+24_ 

### Production ID

When a TV programme gets made and a [cue sheet](https://www.prsformusic.com/-/media/files/prs-for-music/membership/newsletters/newsletter-may-2012/cue-sheets-simple-guide-to-cue-sheets-draft-for-member-discussions-25052012) is submitted to PRS, the production will have a ten-digit ID number

e.g. 7712942508

This will stay the same for the production regardless of the **Broadcast Region**.

### Number of Perfs

The number of times the work was performed to generate the amount of royalties. 

e.g. number of streams, number of plays (of a TV programme)

### Duration

How much of the work was used to generate the royalty. 

If this is a stream, this will probably be blank because to count as a stream a user must play 30s or more of the work. 

If this is a TV usage, it will be the amount of the work that was used (as recorded in the cue sheet) multiplied by the **Number of Perfs**.

### IP1

The first listed owner of the copyright (or percentage) of the work. 

e.g. Birkin Richard John

It's fairly inconsistent though, even though it always points to the same account. In mine I appear as: 

- Birkin Richard John
- Birkin Richard
- Richard John Birkin

Although IP1 is always me in my PRS Statements, it is not always the case that IP1 is the user.

It can also be a company e.g. _Abbey Road Masters, Atmostphere Music Ltd, Sound Pocket Music_ 

### IP2

Another owner of the copyright (or percentage) of the work.

See IP1. 

### IP3

Another owner of the copyright (or percentage) of the work.

See IP1.

### IP4

Another owner of the copyright (or percentage) of the work.

See IP1.

Note: there may be more than 4 owners of the copyright of the work, but only 4 are included in Statements.

### Tunecode

The PRS-specific code for the work. 

Note: A work can have multiple Tunecodes. Whenever a copyright holder changes some data for the work e.g. switching Publisher, PRS will generate a new Tunecode. 

In this way, any future royalties will be distributed to the new publisher, and any old royalties that have come in since the change will be given to the old publisher. Supposedly. 

This needs verifying.

### ISWC

International Standard Musical Work Code

e.g. T9212482809

An internationally recognised reference number for the identification of musical works.

### WID

No idea. But it's unusally the same as the **Tunecode**.

### Catalogue Number

e.g. 5UFZXWYVJU4BKXIXKI1XXJ

TBC

### Invoice Number

e.g. 452872

Presumably an internal reference for PRS, referring to the invoice they sent to the company that notifies them of royalties owed.

### Currency

e.g. GBP, EUR

Refers to the currency of the **Invoice**

### Works Share Transfer From

e.g. 1.119

An amount in GBP that was paid in the past.

**NOTE: Rows with data in the following columns will show empty data for Amount (performance revenue)**

### Works Share Transfer To

e.g. 0.69

An amount in GBP that is the new adjusted payment. 

**NOTE: Total of the rows in this column + Amount (performance revenue) = the amount the user receives in their bank account.**

### Old Share

e.g. 100

A percentage share of the Work that has been changed.

### New Share

e.g. 50

A percentage share of the Work that has been updated from a previous row where the % or amount was different.

### Adjustment Reason

e.g. _Fixed Point Reconcilitation_

A note about why they share was changed. Assuming these explanations are template and refer to something complicated we'll probably uncover later.
