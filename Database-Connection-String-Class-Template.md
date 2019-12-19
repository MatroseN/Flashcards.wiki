```cs
namespace Flashcards.Database
{
    public class DbConnectionString
    {

        public string ConnectionString { get => connectionString; set => connectionString = value; }

        private string connectionString = "Server=localhost;Database=flashcards;User ID=root;Password=Schecterhellraisersolo6;Pooling=false;SslMode=none;convert zero datetime=True;";
    }
}
```