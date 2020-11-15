Welcome to the Lighteous.Pokayoke wiki.

Project insipiration comes from: https://en.wikipedia.org/wiki/Poka-yoke

Code Example:

var testHarness = new TestHarness(new List<IPokayoke> { new InternetConnectionPokayoke()
                                                              , new PingPokayoke("www.yahoo.com")
                                                              , new DatabasePokayoke(connString, DbConnectionType.SQLServer)
                                                              , new WebServicePokayoke("Temp Converter Service", "https://www.w3schools.com/XML/tempconvert.asmx")
                                                              , new WebAPIPokayoke("Cat Facts API", "https://cat-fact.herokuapp.com", "/facts/58e0088b0aac31001185ed09")
                                                              , new DirectoryPokayoke("Base Directory", Environment.CurrentDirectory)
                                        });
testHarness.Test();

if(testHarness.Pass) {
   // TODO: All resources are available, let's do our stuff now!
}
else {
   // Write results to the console
   foreach (var evt in testHarness.Events) {
      Console.WriteLine(evt.Note);
   }
}