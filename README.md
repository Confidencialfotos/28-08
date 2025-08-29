using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;
using static System.Console;

namespace ConsoleApp1
{
    internal class Program
    {
        static void Main(string[] args)
        {
            int numero = 1280;
            if (numero % 2 == 0)
            {
                WriteLine($"0 {numero} e par!");
            }
            else
            {
                WriteLine($"0 {numero} e impar!");
             }
             ReadKey();
        }
    }
}
