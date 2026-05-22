import java.util.Scanner;

public class HotelReservationSystem {

    public static void main(String[] args) {

        Scanner sc = new Scanner(System.in);

        int availableRooms = 10;
        int bookedRooms = 0;

        int choice, rooms;

        do {

            System.out.println("\n===== Hotel Reservation System =====");
            System.out.println("1. Book Room");
            System.out.println("2. Cancel Booking");
            System.out.println("3. View Details");
            System.out.println("4. Exit");

            System.out.print("Enter your choice: ");
            choice = sc.nextInt();

            switch (choice) {

                case 1:

                    System.out.print("Enter number of rooms to book: ");
                    rooms = sc.nextInt();

                    if (rooms <= availableRooms) {

                        availableRooms -= rooms;
                        bookedRooms += rooms;

                        System.out.println("Room booked successfully.");

                    } else {

                        System.out.println("Rooms not available.");
                    }

                    break;

                case 2:

                    System.out.print("Enter number of rooms to cancel: ");
                    rooms = sc.nextInt();

                    if (rooms <= bookedRooms) {

                        bookedRooms -= rooms;
                        availableRooms += rooms;

                        System.out.println("Booking cancelled successfully.");

                    } else {

                        System.out.println("Invalid cancellation request.");
                    }

                    break;

                case 3:

                    System.out.println("\n===== Booking Details =====");
                    System.out.println("Available Rooms: " + availableRooms);
                    System.out.println("Booked Rooms: " + bookedRooms);

                    break;

                case 4:

                    System.out.println("Exiting Program...");
                    break;

                default:

                    System.out.println("Invalid Choice.");
            }

        } while (choice != 4);

        sc.close();
    }
}
