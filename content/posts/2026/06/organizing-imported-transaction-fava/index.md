+++
date = '2026-07-22T18:19:11+02:00'
draft = false
title = 'Organizing Imported Transactions in Fava'
tags = ["beancount", "fava", "python"]
+++

Recently, I wrote a short introduction to Beancount[^beancount]. As I already mentioned there, one of the biggest challenges when using such a tool is importing data from different financial institutions.

Beancount provides a standardized API[^beangulp] for writing importers, so creating custom integrations is relatively easy.
<!--more-->
In my case, I have three sources of data:
* A bank where I keep my savings account and my current account
* An online currency exchange service
* A brokerage account (with multiple subaccounts)

Fortunately, this is still a fairly small number of sources, and their export formats do not change very often. 
As a result, importing the data itself has never really been a problem.

# The problem with the default importer

For a long time, I used the built-in interface of Fava[^fava] to import data. 
It is not the most advanced, but it was more than sufficient for my needs.
{{< image_row caption="Built-in importer" >}}
    {{< image alt="Builtin importer - select file" src="builtin_importer_select.png" fit="550x300">}}
    {{< image alt="Builtin importer - preview entry" src="builtin_importer_edit.png" fit="300x300">}}
{{< /image_row >}}


The first real issue appeared when I wanted to manually edit one of the previously imported transactions.
It turned out that all entries were stored in one single file (the default bean file).
While this is still manageable for small numbers of transactions, it quickly becomes a problem when the number of transactions grows.

The natural solution seemed to be to split the transactions into separate files, organized by institution and month.

`institution/year/month.bean`

I started looking for an existing solution before implementing it myself.
The first stop was the Fava documentation where I discovered the `insert-entry`[^insert-entry] directive.

It allows you to add a special entry to a file, instructing Fava to insert matching transactions before that entry.

At first glance, this seemed like a good idea, but in practice it only works if the destination file and its corresponding `insert-entry` already exist.
This means that I had to constantly create new files and maintain their structure.

This forced me to rethink my approach, and I decided to implement my own plugin.

# A new plugin

I created a new plugin *fava-import-manager*.
There are plenty of plugins available online, so building one turned out to be fairly straightforward.

{{< image alt="Fava Import Manager - preparing batch" caption="Fava Import Manager - Batch import" src="select.png" fit="600x400">}}


Just like the default importer, my plugin allows selecting a batch of files to be processed together.

{{< image alt="Fava Import Manager - reviewing data" caption="Fava Import Manager - Review" src="review.png" fit="600x400">}}

Once the analysis is complete, the plugin displays a list of identified transactions.
Each transaction can be skipped or corrected before being saved to the ledger.

Finally, the plugin automatically writes transactions to the appropriate files according to the chosen directory structure.

The output directory structure is fully configurable. For example:
```python
CONFIG = Config(
    aggregate_bean_path=Path("import-manager.bean"),
    importers=[
        ImporterConfig(
            importer=SimpleCSVImporter(),
            entry_file_template="{year}/{month}/data.bean",
        )
    ],
)

```

The overall workflow remains almost identical to Fava's built-in importer. 
It still relies on the same importer API, but I no longer have to manually create destination files or reorganize transactions after each import.

If you'd like to try it yourself, you can find the project on GitHub: [fava-import-manager](https://github.com/XertDev/fava-import-manager)

[^beancount]: [Beancount: Double-Entry Accounting from Text Files](https://beancount.github.io/docs/)
[^fava]: [Fava - web interface for Beancount](https://github.com/beancount/fava)
[^insert-entry]: [insert-entry - fava directive](https://fava.pythonanywhere.com/example-beancount-file/help/options)
[^beangulp]: [beangulp - Importers framework for Beancount](https://github.com/beancount/beangulp)