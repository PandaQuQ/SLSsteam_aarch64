RID ?= linux-x64

bin/Release/net9.0/$(RID)/publish/schema-grabber: Program.cs schema-grabber.csproj
	dotnet publish -r $(RID)

clean:
	rm -rf "obj/" "bin/"
