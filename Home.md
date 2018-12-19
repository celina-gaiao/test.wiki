Welcome to the test wiki!
property exportFileExtension : "xlsx"

display dialog "Please drag and drop folder" default answer "/Users/celina/Desktop/test_input"

set originalPath to the text returned of the result

tell application "Finder"
	set p to path to desktop
	set defaultDestinationFolder to ((path to desktop folder as string) & "Done")
	
	if (not (exists defaultDestinationFolder)) then
		make new folder at p with properties {name:"Done"}
	end if
	set fl to files of folder (POSIX file originalPath as alias)
end tell

repeat with f in fl
	log f
	tell application "Numbers"
		open f
		try
			if not (exists document 1) then error number -128
			
			-- DERIVE NAME AND FILE PATH FOR NEW EXPORT FILE
			set documentName to the name of the front document
			if documentName ends with ".numbers" then ¬
				set documentName to text 1 thru -9 of documentName
			
			tell application "Finder"
				log "celina"
				
				set newExportFileName to documentName & "." & exportFileExtension
				set incrementIndex to 1
				repeat until not (exists document file newExportFileName of defaultDestinationFolder)
					set newExportFileName to ¬
						documentName & "-" & (incrementIndex as string) & "." & exportFileExtension
					set incrementIndex to incrementIndex + 1
				end repeat
				log newExportFileName
			end tell
			
			set the targetFileHFSPath to (defaultDestinationFolder as string) & newExportFileName
			log targetFileHFSPath
			-- EXPORT THE DOCUMENT
			with timeout of 1200 seconds
				export front document to file targetFileHFSPath as Microsoft Excel
			end timeout
			
		on error errorMessage number errorNumber
			display alert "EXPORT PROBLEM" message errorMessage
			error number -128
		end try
		
	end tell
end repeat
