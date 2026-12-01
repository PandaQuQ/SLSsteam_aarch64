RID ?= linux-x64

bin/Release/net9.0/$(RID)/publish/ticket-grabber: Program.cs ticket-grabber.csproj
	dotnet publish -r $(RID)

clean:
	rm -rf "obj/" "bin/"
