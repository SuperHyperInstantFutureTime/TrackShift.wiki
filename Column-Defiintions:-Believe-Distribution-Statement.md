_Believe is a global digital music company headquartered in France which provides digital solutions for artists and labels. Believe has several brands including TuneCore, Nuclear Blast, Naïve, Groove Attack and AllPoints. Believe is one of the world’s leading digital music companies._

_Thanks to our innovative digital distribution and promotion technology, you can deliver all your releases across multiple format - Singles, EPs, Albums – on 350+ major stores, including local & specific platforms in the highest quality. All your content is checked by specialists before being sent to platforms and protected thanks to our highly effective anti-leaks process._

_Besides digital distribution, we also offer global physical distributions thanks to an extensive network of physical distribution partners around the world and a team of locally based experts who are able to manage and optimize your physical distribution. Our team can help you distribute your physical records in stores in more than 50 countries._

## Important Note

Believe generate a monthly and a quarterly royalty report. The quarterly report contains the previous three months, but there is no single report for the third month of each quarter. 

E.g.

January Report = total for jan
February Report = total for feb
Q1 Report = total for jan + feb + march
April Report = total for april
May Report = total for may
Q2 Report = total for april + may + june
July Report
August Report
Q3 Report
October Report
November Report
Q4 Report

So it's recommended to import quarterly statements to TrackShift, unless the importer can spot the duplicates from the previous months in the quarterly upload that follows. Feels clumsy.

A further complication is that the royalty reports do not match a distribution payment, since the user has to request payment after their balance is over 100 EUR. 

You can sort of work this out in the historical transactions while logged in to Believe. The onus is on the user to do that though. 

Also, the amounts are in EUR. So a user in the UK whose other statements are in GBP, the amounts in the Believe statements won't match up. 

A possible solution would be to merge uploads into a single TS merged upload that can then have a TS amount entered as the GBP equivalent of the EUR contents. Each row's Net Value would be a % of the total EUR, so when the total is converted to GBP by the user, the Net Value of each row is the matching % of GBP as it was EUR.

## Format

These CSV statements look like this: 

`Time Travel Opps;"Richard J. Birkin";"Twinklebox";"3614599295791";"3614599295791";"TTO*11";"Time Travel Opps";"Twinklebox ";"GB-LE8-11-00002";"GB-LE8-11-00002";"TTO*11";"Time Travel Opps";" ";"";"";"2019-01-01";"2019-01-01";"Facebook / Instagram";"Worldwide";"Stream";"";"1";"EUR";"0.001997";"0.000000";"0.001997140200000";"0.7";"0.001397998140000";"0.0000000000000000000000000000000000"`

The header rows are:

`Label Name;"Artist Name";"Release title";"UPC";"Delivered UPC";"Release Catalog nb";"Release Producer";"Track title";"ISRC";"Delivered ISRC";"Track Catalog nb";"Track Producer";"Release type";"CSV_SONG_VERSION";"CSV_SONG_REMIXER";"Reporting month";"Sales Month";"Platform";"Country / Region";"Sales Type";"Streaming Subscription Type";"Quantity";"Client Payment Currency";"Unit Price";"Mechanical Fee";"Gross Revenue";"Client share rate";"Net Revenue";"Withholding Tax"`


## Definitions


**Label Name**

The name of the record label.
e.g. Time Travel Opps

**Artist Name**

The name of the artist.
e.g. Richard J. Birkin

**Release title**

The name of the release (album title, single title, EP title)
e.g. Twinklebox

**UPC**

Universal Product Code.
e.g. 3614599295791

**Delivered UPC**

Unsure why this is repeated. Assuming that in some cases Believe will use their own UPC above, and put the one they were given here.
e.g. 3614599295791

**Release Catalog nb**

I had asterisks in my catalogue numbers. 
e.g. TTO*11

Other examples are, TG141CD (Touch and Go CD release 141 (the first Shellac album)

**Release Producer**

I put the label name here. I can't remember why. This could be a person's name like Rick Rubin.
e.g. Time Travel Opps

**Track title**

The title of the tune.
e.g. Twinklebox

**ISRC**

International Standard Recording Code. Probably the most important bit of data for us to link with the tune as it appears in PRS statements.
e.g. GB-LE8-11-00002

**Delivered ISRC**

Same assumption as with the Delivered UPC above.
e.g. GB-LE8-11-00002

**Track Catalog nb**

The catalogue number of the track. In case it's different than the catalogue number of the release.
e.g. TTO*11

**Track Producer**

The track producer in case it's different to the producer of the release.
e.g. Time Travel Opps

**Release type**

e.g. Music release

**CSV_SONG_VERSION**

In the case that this is a different version of an existing tune. e.g. a remix, remaster or instrumental.
e.g. Haiku Salut Remix

**CSV_SONG_REMIXER**

The person/artist who did the remix if it is a remix. 
e..g Haiku Salut

**Reporting month**

Format YYYY-MM-DD
e.g. 2019-01-01

**Sales Month**

Format YYYY-MM-DD
e.g. 2019-01-01

**Platform**

Where the usage took place.
e.g. Facebook / Instagram

**Country / Region**

e.g. Worldwide

**Sales Type**

The type of activity that generated the income.
e.g. Stream

**Streaming Subscription Type**

I don't have anything for this as far as I can see from my data.

**Quantity**

The amount of times it was streamed/sold.
e.g. 1

**Client Payment Currency**

The currency that the income was received by Believe in.
e.g. EUR

**Unit Price**

The price of the sale/stream.
e.g. 0.001997

**Mechanical Fee**

In the case of physical sales, the fee that should be applied. I don't have anything for this as I haven't done physical distribution with Believe.
e.g. 0.000000

**Gross Revenue**

e.g. 0.001997140200000

**Client share rate**

Percentage as decimal. Typically digital vendors take a 30% cut.
e.g. 0.7

**Net Revenue**

_Gross revenue_ multiplied by _Client share rate_.
e.g. 0.001397998140000

**Withholding Tax**

e.g. 0.0000000000000000000000000000000000

