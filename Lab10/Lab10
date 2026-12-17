using System;
using System.Globalization;
using System.Text;

namespace Practice07
{
    internal class Program
    {
        const int Capacity = 100;

        static int[] ids = new int[Capacity];
        static string[] clients = new string[Capacity];
        static string[] photographers = new string[Capacity];
        static DateTime[] shootDates = new DateTime[Capacity];
        static int[] hours = new int[Capacity];
        static double[] prices = new double[Capacity];
        static int[] typeIds = new int[Capacity];
        static bool[] isPaid = new bool[Capacity];

        static int count = 0;
        static int nextId = 1;

        static void Main(string[] args)
        {
            Console.OutputEncoding = Encoding.UTF8;

            while (true)
            {
                Console.WriteLine("\nменю:");
                Console.WriteLine("1. додати запис");
                Console.WriteLine("2. показати всі записи");
                Console.WriteLine("3. заповнити тестовими даними");
                Console.WriteLine("0. вихід");

                int choice = ReadInt("вибір: ", 0, 3);

                if (choice == 0) break;

                switch (choice)
                {
                    case 1:
                        AddRecord();
                        break;
                    case 2:
                        PrintAllRecords();
                        break;
                    case 3:
                        SeedSampleData();
                        break;
                }
            }
        }

        // завдання за темою 25 фотостудія
        static void AddRecord()
        {
            if (count == Capacity)
            {
                Console.WriteLine("сховище заповнене.");
                return;
            }

            string client = ReadText("клієнт: ");
            string photographer = ReadText("фотограф: ");
            DateTime shootDate = ReadDate("дата зйомки (дд.мм.рррр): ");
            int duration = ReadInt("тривалість (год, 1-12): ", 1, 12);
            double price = ReadDouble("вартість (грн): ", 0, 100000);
            int typeId = ReadInt("код типу зйомки (1-портрет, 2-весілля, 3-предметна, 4-репортаж): ", 1, 4);
            bool paid = ReadBool("оплачено (так/ні): ");

            ids[count] = nextId;
            clients[count] = client;
            photographers[count] = photographer;
            shootDates[count] = shootDate;
            hours[count] = duration;
            prices[count] = price;
            typeIds[count] = typeId;
            isPaid[count] = paid;

            count++;
            nextId++;

            Console.WriteLine($"додано запис №{ids[count - 1]}.");
        }

        static void PrintAllRecords()
        {
            if (count == 0)
            {
                Console.WriteLine("записів поки немає.");
                return;
            }

            Console.WriteLine(
                $"{"№",4} {"клієнт",-20} {"фотограф",-20} {"дата",12} {"год",5} {"вартість",10} {"тип",5} {"оплата",8}"
            );
            Console.WriteLine(new string('-', 90));

            for (int i = 0; i < count; i++)
            {
                string paidMark = isPaid[i] ? "так" : "ні";
                Console.WriteLine(
                    $"{ids[i],4} {clients[i],-20} {photographers[i],-20} {shootDates[i].ToString("dd.MM.yyyy"),12} {hours[i],5} {prices[i],10:f2} {typeIds[i],5} {paidMark,8}"
                );
            }

            Console.WriteLine($"\nзаписів: {count}.");

            double totalRevenue = CalculateTotalRevenue(prices, isPaid, count);
            Console.WriteLine($"загальна сума оплачених замовлень: {totalRevenue:f2} грн.");
        }

        static void SeedSampleData()
        {
            string[] sampleClients =
            {
                "коваль олена",
                "дідик роман",
                "пилипчинець марта",
                "гаврош іван",
                "левдар софія",
                "мотря андрій"
            };

            string[] samplePhotographers =
            {
                "мельник ірина",
                "бондар тарас",
                "мельник ірина",
                "ткаченко олег",
                "бондар тарас",
                "ткаченко олег"
            };

            DateTime[] sampleDates =
            {
                new DateTime(2026, 11, 10),
                new DateTime(2026, 11, 12),
                new DateTime(2026, 11, 15),
                new DateTime(2026, 11, 18),
                new DateTime(2026, 11, 20),
                new DateTime(2026, 11, 25)
            };

            int[] sampleHours = { 2, 6, 1, 3, 4, 2 };
            double[] samplePrices = { 2400.00, 9500.00, 1200.00, 3600.00, 5200.00, 2000.00 };
            int[] sampleTypes = { 1, 2, 3, 4, 1, 3 };
            bool[] samplePaid = { true, true, false, true, false, true };

            int added = 0;
            for (int i = 0; i < sampleClients.Length; i++)
            {
                if (count == Capacity)
                {
                    Console.WriteLine("сховище заповнене, решту тестових записів не додано.");
                    break;
                }

                ids[count] = nextId;
                clients[count] = sampleClients[i];
                photographers[count] = samplePhotographers[i];
                shootDates[count] = sampleDates[i];
                hours[count] = sampleHours[i];
                prices[count] = samplePrices[i];
                typeIds[count] = sampleTypes[i];
                isPaid[count] = samplePaid[i];

                count++;
                nextId++;
                added++;
            }

            Console.WriteLine($"додано тестових записів: {added}.");
        }

        static double CalculateTotalRevenue(double[] pricesArray, bool[] paidArray, int currentCount)
        {
            if (currentCount == 0)
            {
                return 0.0;
            }

            double sum = 0.0;
            for (int i = 0; i < currentCount; i++)
            {
                if (paidArray[i])
                {
                    sum += pricesArray[i];
                }
            }

            return sum;
        }

        static string ReadText(string prompt)
        {
            while (true)
            {
                Console.Write(prompt);
                string input = (Console.ReadLine() ?? string.Empty).Trim();
                if (input.Length > 0)
                {
                    return input;
                }
                Console.WriteLine("поле не може бути порожнім.");
            }
        }

        static int ReadInt(string prompt, int min, int max)
        {
            while (true)
            {
                Console.Write(prompt);
                string input = (Console.ReadLine() ?? string.Empty).Trim();
                if (int.TryParse(input, out int value) && value >= min && value <= max)
                {
                    return value;
                }
                Console.WriteLine($"потрібне ціле число від {min} до {max}.");
            }
        }

        static double ReadDouble(string prompt, double min, double max)
        {
            while (true)
            {
                Console.Write(prompt);
                string input = (Console.ReadLine() ?? string.Empty).Trim().Replace(',', '.');
                if (double.TryParse(input, NumberStyles.Float, CultureInfo.InvariantCulture, out double value) && value >= min && value <= max)
                {
                    return value;
                }
                Console.WriteLine($"потрібне число від {min} до {max}.");
            }
        }

        static DateTime ReadDate(string prompt)
        {
            while (true)
            {
                Console.Write(prompt);
                string input = (Console.ReadLine() ?? string.Empty).Trim();
                if (DateTime.TryParseExact(input, "dd.MM.yyyy", CultureInfo.InvariantCulture, DateTimeStyles.None, out DateTime value))
                {
                    return value;
                }
                Console.WriteLine("потрібна коректна дата у форматі дд.мм.рррр.");
            }
        }

        static bool ReadBool(string prompt)
        {
            while (true)
            {
                Console.Write(prompt);
                string input = (Console.ReadLine() ?? string.Empty).Trim().ToLower();
                if (input == "так") return true;
                if (input == "ні") return false;
                Console.WriteLine("введіть «так» або «ні».");
            }
        }
    }
}
