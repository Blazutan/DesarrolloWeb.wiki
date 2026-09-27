```java
import java.util.ArrayList;
import java.util.Scanner;

public class Mesa {

    private int id;
    private int numero;
    private String estado;

    public Mesa(int id, int numero, String estado) {
        this.id = id;
        this.numero = numero;
        this.estado = estado;
    }

    public int getId() {
        return id;
    }

    public int getNumero() {
        return numero;
    }

    public void setNumero(int numero) {
        this.numero = numero;
    }

    public String getEstado() {
        return estado;
    }

    public void setEstado(String estado) {
        this.estado = estado;
    }

    @Override
    public String toString() {
        return "ID: " + id +
               " | Número: " + numero +
               " | Estado: " + estado;
    }

    public static void main(String[] args) {

        Scanner scanner = new Scanner(System.in);

        ArrayList<Mesa> mesas = new ArrayList<>();

        int siguienteId = 1;
        int opcion;

        do {

            System.out.println("\n--- CRUD MESA ---");
            System.out.println("1. Crear");
            System.out.println("2. Consultar");
            System.out.println("3. Actualizar");
            System.out.println("4. Eliminar");
            System.out.println("0. Salir");
            System.out.print("Seleccione una opción: ");

            opcion = scanner.nextInt();

            switch (opcion) {

                case 1:

                    System.out.print("Número de mesa: ");
                    int numero = scanner.nextInt();

                    System.out.print("Estado: ");
                    String estado = scanner.next();

                    Mesa mesa = new Mesa(
                            siguienteId,
                            numero,
                            estado
                    );

                    mesas.add(mesa);

                    siguienteId++;

                    System.out.println("Mesa creada correctamente.");

                    break;

                case 2:

                    System.out.println("\n--- MESAS ---");

                    if (mesas.isEmpty()) {
                        System.out.println("No hay mesas.");
                    } else {

                        for (Mesa m : mesas) {
                            System.out.println(m);
                        }
                    }

                    break;

                case 3:

                    System.out.print("Ingrese el ID de la mesa: ");
                    int idActualizar = scanner.nextInt();

                    Mesa mesaActualizar = null;

                    for (Mesa m : mesas) {

                        if (m.getId() == idActualizar) {
                            mesaActualizar = m;
                            break;
                        }
                    }

                    if (mesaActualizar != null) {

                        System.out.print("Nuevo número: ");
                        int nuevoNumero = scanner.nextInt();

                        System.out.print("Nuevo estado: ");
                        String nuevoEstado = scanner.next();

                        mesaActualizar.setNumero(nuevoNumero);
                        mesaActualizar.setEstado(nuevoEstado);

                        System.out.println("Mesa actualizada.");

                    } else {

                        System.out.println("Mesa no encontrada.");
                    }

                    break;

                case 4:

                    System.out.print("Ingrese el ID de la mesa: ");
                    int idEliminar = scanner.nextInt();

                    Mesa mesaEliminar = null;

                    for (Mesa m : mesas) {

                        if (m.getId() == idEliminar) {
                            mesaEliminar = m;
                            break;
                        }
                    }

                    if (mesaEliminar != null) {

                        mesas.remove(mesaEliminar);

                        System.out.println("Mesa eliminada.");

                    } else {

                        System.out.println("Mesa no encontrada.");
                    }

                    break;

                case 0:

                    System.out.println("Programa terminado.");

                    break;

                default:

                    System.out.println("Opción inválida.");
            }

        } while (opcion != 0);

        scanner.close();
    }
}
```
