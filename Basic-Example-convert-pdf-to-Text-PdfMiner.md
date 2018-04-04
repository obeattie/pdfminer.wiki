**# PDFMINER**
### How Converte Pdf to Text and save on file 
* This is a minimal example how convert pdf to text:
 `def convert_pdf_to_txt(path):`
     `rsrcmgr = PDFResourceManager()`
     `retstr = StringIO()`
     `codec = 'utf-8'`
     `laparams = LAParams()`
     `device = TextConverter(rsrcmgr, retstr, codec=codec, laparams=laparams)`
     `fp = file(path, 'rb')`
     `interpreter = PDFPageInterpreter(rsrcmgr, device)`
     `password = ""`
     `maxpages = 0`
     `caching = True`
     `pagenos=set()`

     `for page in PDFPage.get_pages(fp, pagenos, maxpages=maxpages, password=password,caching=caching, check_extractable=True):`
         `interpreter.process_page(page)`

     `text = retstr.getvalue()`

     `fp.close()`
     `device.close()`
     `retstr.close()`
     `return text #this is your data extract from pdf`

if do you would like write o save this text on file.txt only add this before return text:
`    text_file = open("path/to/filName.txt", "w")`
    `text = re.sub("\s\s+", " ", text)`
    `text_file.write("%s" % text)`
    `text_file.close()`
**good Luck ..!!**