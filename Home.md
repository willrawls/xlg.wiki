Welcome to the xlg wiki!

# Very much a work in progress

## Qk Scrptr (XLG Quick Scripter)

  - Note: The  ~~x: syntax was chosen as there is no known programming language/tool that uses ~~xyz: style delimiters
  - This allows us to write c# code that generates C# code without going mad

### Commands:

~~To:

	Start sending output to the indicated file (overwriting file)
	Example: ~~To: Fred.txt

~~AppendTo:

	Start sending output to the indicated file (appending to file or creating)
	Example: ~~AppendTo: Fred.txt
	
~~Start:
	Code to go inside the Start() function which is called before line 1 is processed (in the Exe template)

~~Finish:
	Code to go inside the Finish() function which is called after the last line is successfully processed (in the Exe template)
	
~~Using:

	Top of file using statements. Use the assembly name for framework DLLs.
	Other DLLs must be copied to the output folder
	DLLs in use by qkScrptr can also be referenced easily
	Example:
		~~Using:
		System.Text.Xml
		MetX.Standard.Libary
			or
		using MetX.Standard.Library;

~~Members:

	Code inside the class but not inside a function. Add properties, fields, functions, enums and sub classes here
	
~~Line:

	Code to run for each line in the target file
	Each line passes:
		line = the text of the line
		number = the line number in the file
		
~~:%line%

	Shorthand for Output.WriteLine($"{line}");
	Very useful for simple appends. 
	Doesn't handle more than simple object and array references 
		(%x% or %x[y]% is fine but %x.First(y => y == z).Alpha% not so much)
		
	More complex you should use the Output object
	Example:
		var x = "Fred";
		var y = "George";
		~~:The value of x is %x% and the value of y is '%y%'
		
~~[[:
~~]]:

	Short hand for having many ~~: lines in a row.
	Example
		~~[[:
		The value of x is %x% 
		The value of y is '%y%'
		~~EndString:

## An example script: Extract tweets from a Twitter archive export

- In QkScrptr click "Add script"
- For the name type: Extract full_text tweets
- Set Input to "File", then enter the full path to the tweet.js file in your archive
- Set Output to "Notepad"
- The other fields leave alone
- In the script editor paste the following code

<pre>
if(line.Contains("\"full_text\""))
{
	var text = line.TokenAt(2, " : ")
				.Replace("\"", "")
				.Trim()
				.TokensBeforeLast(",");
	Output.Append(" => ");
	Output.AppendLine(text);
}
else if(line.Contains("created_at"))
{
	string text = line.TokenAt(2, " : ")
				.Replace("\"", "")
				.Trim()
				.TokensBeforeLast(",")
				;
	string date = text.LastToken()
					+ "-" + text.TokenAt(2)
					+ "-" + text.TokenAt(3)
					+ " at " + text.TokenAt(4)
					;
	Output.Append(date);
}
</pre>

- Click "Run current script" (note: this automatically saves the script and script file)
- When run, the code is executed for each line in tweet.js looking for lines containing 'full_text' or 'created_at'
  - When created_at is encountered, the date and time are extracted in a more readable format and sent to the output (no new line sent)
  - When full_text is encountered, the text content of the tweet is extracted and written to output (new line included)
- When finished, notepad should open and show you the results, one line per tweet.

