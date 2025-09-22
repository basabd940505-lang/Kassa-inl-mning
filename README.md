using System;
using System.Collections.Generic;
using System.Globalization;
using System.IO;
using System.Linq;

namespace Kassasystem
{
    public enum PriceType
    {
        Unit = 0, // per styck
        Kilo = 1  // per kilo
    }

    public class Product
    {
        public int Id { get; private set; }
        public string Name { get; private set; }
        public decimal Price { get; private set; }
        public PriceType PriceType { get; private set; }

        public Product(int id, string name, decimal price, PriceType priceType)
        {
            Id = id;
            Name = name;
            Price = price;
            PriceType = priceType;
        }
    }

    public class CartItem
    {
        public Product Product { get; private set; }
        public decimal Quantity { get; private set; }

        public CartItem(Product product, decimal quantity)
        {
            Product = product;
            Quantity = quantity;
        }

        public void AddQuantity(decimal quantity)
        {
            Quantity += quantity;
        }

        public decimal LineTotal()
        {
            return Product.Price * Quantity;
        }
    }

    public class Sale
    {
        private readonly List<CartItem> _items = new List<CartItem>();

        public IList<CartItem> Items
        {
            get { return _items.AsReadOnly(); }
        }

        public void Add(Product product, decimal quantity)
        {
            CartItem existing = _items.FirstOrDefault(i => i.Product.Id == product.Id);
            if (existing != null)
            {
                existing.AddQuantity(quantity);
            }
            else
            {
                _items.Add(new CartItem(product, quantity));
            }
        }

        public decimal Total()
        {
            decimal sum = 0m;
            foreach (var i in _items)
                sum += i.LineTotal();
            return sum;
        }
    }

    public class ProductRepository
    {
        private readonly string _filePath;

        public ProductRepository(string filePath)
        {
            _filePath = filePath;
            EnsureFile();
        }

        public List<Product> LoadAll()
        {
            var list = new List<Product>();

            string[] lines = File.ReadAllLines(_filePath);
            foreach (string raw in lines)
            {
                string line = raw.Trim();
                if (string.IsNullOrWhiteSpace(line) || line.StartsWith("#"))
                    continue;

                string[] parts = line.Split(';');
                if (parts.Length != 4)
                    continue;

                int id;
                if (!int.TryParse(parts[0], out id))
                    continue;

                string name = parts[1].Trim();

                decimal price;
                var sv = CultureInfo.GetCultureInfo("sv-SE");
                if (!decimal.TryParse(parts[2], NumberStyles.Number, sv, out price))
                {
                    if (!decimal.TryParse(parts[2], NumberStyles.Number, CultureInfo.InvariantCulture, out price))
                        continue;
                }

                PriceType priceType;
                if (!Enum.TryParse<PriceType>(parts[3], true, out priceType))
                    continue;

                list.Add(new Product(id, name, price, priceType));
            }

            return list;
        }

        private void EnsureFile()
        {
            string dir = Path.GetDirectoryName(_filePath);
            if (!string.IsNullOrEmpty(dir) && !Directory.Exists(dir))
            {
                Directory.CreateDirectory(dir);
            }

            if (!File.Exists(_filePath))
            {
                var sample = new[]
                {
                    "# id;name;price;pricetype (PriceType: Unit eller Kilo)",
                    "300;Banan;22,90;Kilo",
                    "101;Mjölk 1L;14,90;Unit",
                    "102;Bröd;29,90;Unit",
                    "500;Äpple;29,50;Kilo"
                };
                File.WriteAllLines(_filePath, sample);
            }
        }
    }

    public class ReceiptWriter
    {
        public void WriteReceipt(Sale sale)
        {
            DateTime now = DateTime.Now;
            string fileName = string.Format("RECEIPT_{0:yyyyMMdd}.txt", now);
            using (var sw = new StreamWriter(fileName, true, System.Text.Encoding.UTF8))
            {
                sw.WriteLine("----- RECEIPT START -----");
                sw.WriteLine("Tid: " + now.ToString("yyyy-MM-dd HH:mm:ss"));
                foreach (CartItem item in sale.Items)
                {
                    string unit = item.Product.PriceType == PriceType.Unit ? "st" : "kg";
                    sw.WriteLine(string.Format(
                        "{0} ({1}) x {2} {3} á {4:0.00} kr = {5:0.00} kr",
                        item.Product.Name,
                        item.Product.Id,
                        item.Quantity.ToString("0.###", CultureInfo.InvariantCulture),
                        unit,
                        item.Product.Price,
                        item.LineTotal()
                    ));
                }
                sw.WriteLine(string.Format("TOTALT: {0:0.00} kr", sale.Total()));
                sw.WriteLine("------ RECEIPT END ------");
                sw.WriteLine();
            }
        }
    }

    public class Program
    {
        public static void Main(string[] args)
        {
            // Se till att svenska formateringar funkar i konsolen
            try { Console.OutputEncoding = System.Text.Encoding.UTF8; } catch { }

            var repo = new ProductRepository("Data" + Path.DirectorySeparatorChar + "products.csv");
            List<Product> products = repo.LoadAll();
            var receiptWriter = new ReceiptWriter();

            while (true)
            {
                Console.Clear();
                Console.WriteLine("==== Kassasystem ====");
                Console.WriteLine("1. Ny kund");
                Console.WriteLine("2. Avsluta");
                Console.Write("Val: ");
                string input = Console.ReadLine();

                if (input == "2" || (input != null && input.Equals("q", StringComparison.OrdinalIgnoreCase)))
                {
                    break;
                }
                else if (input == "1")
                {
                    StartNewSale(products, receiptWriter);
                    // Ladda om produkter ifall filen ändrats manuellt
                    products = repo.LoadAll();
                }
            }
        }

        private static void StartNewSale(List<Product> products, ReceiptWriter receiptWriter)
        {
            var sale = new Sale();

            Console.Clear();
            Console.WriteLine("Ny försäljning startad.");
            Console.WriteLine("Kommandon:");
            Console.WriteLine("- <produktid> <antal>  (ex: 300 1)");
            Console.WriteLine("- PAY                  (sparar kvitto och återgår till menyn)");
            Console.WriteLine();
            Console.WriteLine("Tillgängliga produkter:");
            foreach (Product p in products)
            {
                string unit = p.PriceType == PriceType.Unit ? "st" : "kg";
                Console.WriteLine("  {0} - {1} - {2} kr/{3}", p.Id, p.Name, p.Price, unit);
            }
            Console.WriteLine();

            while (true)
            {
                Console.Write("> ");
                string cmdRaw = Console.ReadLine();
                string cmd = cmdRaw == null ? "" : cmdRaw.Trim();

                if (string.IsNullOrWhiteSpace(cmd))
                    continue;

                if (string.Equals(cmd, "PAY", StringComparison.OrdinalIgnoreCase))
                {
                    receiptWriter.WriteReceipt(sale);
                    Console.WriteLine("Betalning (fejk) klar. Kvitto sparat.");
                    Console.WriteLine("Tryck valfri tangent för att återgå till menyn.");
                    Console.ReadKey(true);
                    break;
                }

                string[] parts = cmd.Split(new[] { ' ' }, StringSplitOptions.RemoveEmptyEntries);
                if (parts.Length != 2)
                {
                    Console.WriteLine("Fel format. Använd: <produktid> <antal> (ex: 300 2)");
                    continue;
                }

                int productId;
                if (!int.TryParse(parts[0], out productId))
                {
                    Console.WriteLine("Ogiltigt produktid.");
                    continue;
                }

                decimal quantity;
                if (!TryParseDecimalFlexible(parts[1], out quantity) || quantity <= 0m)
                {
                    Console.WriteLine("Ogiltigt antal. Ange positivt tal (ex: 1 eller 0,5).");
                    continue;
                }

                Product product = products.FirstOrDefault(p => p.Id == productId);
                if (product == null)
                {
                    Console.WriteLine("Produkt hittades inte.");
                    continue;
                }

                if (product.PriceType == PriceType.Unit)
                {
                    quantity = Math.Round(quantity, 0, MidpointRounding.AwayFromZero);
                    if (quantity <= 0m)
                    {
                        Console.WriteLine("Antal styck måste vara minst 1.");
                        continue;
                    }
                }
                else
                {
                    quantity = Math.Round(quantity, 3, MidpointRounding.AwayFromZero);
                }

                sale.Add(product, quantity);

                string unit = product.PriceType == PriceType.Unit ? "st" : "kg";
                decimal lineTotal = product.Price * quantity;
                Console.WriteLine("+ {0} x {1} {2} = {3:0.00} kr", product.Name, quantity, unit, lineTotal);
                Console.WriteLine("Totalt: {0:0.00} kr", sale.Total());
            }
        }

        private static bool TryParseDecimalFlexible(string text, out decimal value)
        {
            // Tillåt både komma och punkt
            var sv = CultureInfo.GetCultureInfo("sv-SE");
            if (decimal.TryParse(text, NumberStyles.Number, sv, out value))
                return true;
            if (decimal.TryParse(text, NumberStyles.Number, CultureInfo.InvariantCulture, out value))
                return true;
            return false;
        }
    }
}
