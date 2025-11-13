
using System;
using System.Collections.Generic;

namespace SistemaNotas
{
    
    // Clase Alumno
    
    public class Alumno
    {
        public string Nombre { get; set; }
        public string NumeroCuenta { get; set; }
        public string Email { get; set; }

        public Alumno(string nombre, string numeroCuenta, string email)
        {
            Nombre = nombre;
            NumeroCuenta = numeroCuenta;
            Email = email;
        }
    }

    
    // Clase Asignatura
    
    public class Asignatura
    {
        public string NombreAsignatura { get; set; }
        public string NombreDocente { get; set; }
        public string Horario { get; set; }

        public Asignatura(string nombreAsignatura, string nombreDocente, string horario)
        {
            NombreAsignatura = nombreAsignatura;
            NombreDocente = nombreDocente;
            Horario = horario;
        }
    }

    
    // Interfaz ICalculoNota
    
    public interface ICalculoNota
    {
        double CalcularNotaFinal();
    }

    
    // Clase Matricula
    
    public class Matricula : ICalculoNota
    {
        public Alumno Alumno { get; set; }
        public Asignatura Asignatura { get; set; }
        public List<double> NotasParciales { get; set; } = new List<double>();

        // Implementación del método de la interfaz
        public double CalcularNotaFinal()
        {
            double suma = 0;
            foreach (double nota in NotasParciales)
            {
                suma += nota;
            }
            return suma;
        }

        // Sobrecarga del método CalcularNotaFinal
        public double CalcularNotaFinal(double n1, double n2, double n3)
        {
            return n1 + n2 + n3;
        }

        //  obtengo mensaje según la nota final
        public string ObtenerMensajeNota(double notaFinal)
        {
            if (notaFinal < 60) return "Reprobado";
            else if (notaFinal < 80) return "Bueno";
            else if (notaFinal < 90) return "Muy Bueno";
            else return "Sobresaliente";
        }

        // Valida las notas con throw
        public void ValidarNotas(double n1, double n2, double n3)
        {
            if (n1 + n2 > 30)
            {
                throw new ArgumentException("La suma de la nota 1 y 2 no debe superar 30 puntos.");
            }
            if (n3 > 40)
            {
                throw new ArgumentException("La nota del tercer parcial no debe superar 40 puntos.");
            }
        }
    }

    
    // Clase principal Program
    
    class Program
    {
        static void Main()
        {
            Console.WriteLine("=== Sistema de Gestión de Matrícula y Notas ===\n");

            // Datos del alumno
            Alumno alumno = new Alumno("Nahum Santos", "20251000", "nahum.santos@unah.edu.hn");

            // Datos de la asignatura
            Asignatura asignatura = new Asignatura("Programación II", "Ing. López", "Lunes y Miércoles 9:00 - 11:00");

            // Crear matrícula
            Matricula matricula = new Matricula
            {
                Alumno = alumno,
                Asignatura = asignatura
            };

            double n1 = 0, n2 = 0, n3 = 0;

            try
            {
                Console.Write("Ingrese la nota del primer parcial (sobre 15): ");
                n1 = double.Parse(Console.ReadLine());

                Console.Write("Ingrese la nota del segundo parcial (sobre 15): ");
                n2 = double.Parse(Console.ReadLine());

                Console.Write("Ingrese la nota del tercer parcial (sobre 40): ");
                n3 = double.Parse(Console.ReadLine());

                // Validar notas
                matricula.ValidarNotas(n1, n2, n3);

                // Agregar notas a la lista
                matricula.NotasParciales.Add(n1);
                matricula.NotasParciales.Add(n2);
                matricula.NotasParciales.Add(n3);

                // Calcular nota final con ambos métodos
                double nota1 = matricula.CalcularNotaFinal();
                double nota2 = matricula.CalcularNotaFinal(n1, n2, n3);

                // Mostrar resultados
                Console.WriteLine("\n=== RESULTADOS ===");
                Console.WriteLine($"Alumno: {alumno.Nombre}");
                Console.WriteLine($"Cuenta: {alumno.NumeroCuenta}");
                Console.WriteLine($"Asignatura: {asignatura.NombreAsignatura}");
                Console.WriteLine($"Docente: {asignatura.NombreDocente}");
                Console.WriteLine($"Horario: {asignatura.Horario}");

                Console.WriteLine($"\nNota Final (Interfaz): {nota1}");
                Console.WriteLine($"Mensaje: {matricula.ObtenerMensajeNota(nota1)}");

                Console.WriteLine($"\nNota Final (Sobrecarga): {nota2}");
                Console.WriteLine($"Mensaje: {matricula.ObtenerMensajeNota(nota2)}");
            }
            catch (FormatException)
            {
                Console.WriteLine("Error: Debe ingresar un valor numérico para las notas.");
            }
            catch (ArgumentException ex)
            {
                Console.WriteLine($"Error de validación: {ex.Message}");
            }

            Console.WriteLine("\n=== Fin del programa ===");
        }
    }
}

