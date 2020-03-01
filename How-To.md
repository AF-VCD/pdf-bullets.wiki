Hello and thanks for reading this tutorial on this AF bullet writing tool that I am making.

The basic intent of this tool is to provide a more user-friendly method of editing bullets. Here are the fundamental problems that I am trying to address:

* Since it's _PARAMOUNT_ that each bullet fits in exactly one line with as little white space as possible, you're pretty much forced to do all mid- and final- level bullet creative writing/editing on the actual PDF itself, so that you know that formatting and spacing is correct.

* Doing actual writing and editing on the actual PDFs suck. The EPR/OPR PDFs only have a few lines of space, and if you try to type more than what can fit, the PDF will stop accepting your inputs. Because of this, most people end up borrowing other sections of the PDF for text storage, or copy-pasting bullets to and from Microsoft Word for bullet storage... a huge waste of time and mental effort. 

At its core, the purpose of this tool is to provide a never-ending textbox with an accurate representation of how bullet text will appear on Air Force PDFs. 

## 

## Importing a PDF 

Do you already have something to start with? For example, an AF1206 PDF with stolen bullets, maybe from your predecessor, subordinate(s), supervisor(s), coworkers, or randomly found online? If so, you are going to want to click the "Import" button (or "Import" dropdown then "PDF") to get those bullets loaded in. Right now, the tool can only handle imports from AF1206, AF707, AF910, and AF911 forms. 

Once you upload a PDF, the tool will do a few things:

1. Scoop out all of the bullets from the PDF and display them on the site
1. Tweak the website text-area and display-area widths to match that of the imported PDF



before you start, make sure you click EPR, OPR, or AWD depending on what you want to work on.

type things in the left text box, and see output on the right text box. You can copy formatted text from the right text box to the actual pdf form, and it should fit well.

You can highlight words or phrases and do an instant thesaurus lookup for it. The thesaurus box is a drop down that you can toggle in the top menu. Click the plus sign next to any synonym to replace your current selection with it.

there is an abbreviations tab where you can type in words that you want abbreviated. You can also make your own comma separated list in excel excel sheet and import them in if you want. The application will do a case sensitive find-replace of all your abbreviations between the left and right text areas.

There are a few save options. You can either save as a “cookie” in your browser, or you can save the raw data as a JSON file if you need to work on a different computer.

For importing, you can import a JSON file that you previously saved, or you can import an actual 1206/EPR/OPR and it should grab the bullet text out of those forms for you.

If you want, you can tweak the form width to something slightly smaller in the top menu. This will prevent the bullet text from being flush with the border.