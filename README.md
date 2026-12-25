# Listing workflow

Turns a folder of product photos into listings on eBay.de, Kleinanzeigen and Vinted. It is plain text, so any AI that can read files can use it.

## Add a product

1. Copy the folder [products/_example](products/_example/info.md) and give it a clear name, for example `products/tommy-blue-packs-6`. Don't start the name with `_`; those folders are skipped.
2. Put your photos in it. For branded items, include a sharp photo of the label or tag.
3. Fill in `info.md`. Leave anything you don't know blank and the AI will ask.

## Start

Say to the AI:

> Read listings/INSTRUCTIONS.md and list the new products

It shows you everything first. **Nothing goes online until you say yes.** You log in to the websites yourself.

## What your AI needs

- **Can read your files and control your browser:** it can do the whole job.
- **Can read your files only:** it writes the texts to `draft.md` in each product folder. You paste them into the websites.
- **Chat only (no file access):** upload `INSTRUCTIONS.md`, `log.csv`, the `sites` and `templates` files, your `info.md` and the photos. You get texts to paste. Afterwards, add the links to `log.csv` yourself.

## Using Dropbox

A Dropbox folder on your computer works too. In Dropbox, make the folder available offline, then tell the AI its full path. Use the same layout: one folder per product, with photos and `info.md`.

## Past listings

[log.csv](log.csv) records what was posted where. Your older photo folders are already covered there, so you don't need to move them.
