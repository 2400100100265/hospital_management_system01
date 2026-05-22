import java.sql.*;
import java.util.Scanner;

public class HospitalManagementSystem {

    // Database Details
    static final String URL = "jdbc:mysql://localhost:3306/hospital_db";
    static final String USER = "root";
    static final String PASSWORD = "root";

    static Connection con;
    static Scanner sc = new Scanner(System.in);

    // Main Method
    public static void main(String[] args) {

        try {
            // Load JDBC Driver
            Class.forName("com.mysql.cj.jdbc.Driver");

            // Establish Connection
            con = DriverManager.getConnection(URL, USER, PASSWORD);

            System.out.println("====================================");
            System.out.println(" HOSPITAL MANAGEMENT SYSTEM ");
            System.out.println("====================================");

            while (true) {

                System.out.println("\n1. Add Patient");
                System.out.println("2. View Patients");
                System.out.println("3. Add Doctor");
                System.out.println("4. View Doctors");
                System.out.println("5. Book Appointment");
                System.out.println("6. View Appointments");
                System.out.println("7. Delete Patient");
                System.out.println("8. Exit");

                System.out.print("\nEnter Your Choice: ");
                int choice = sc.nextInt();

                switch (choice) {

                    case 1:
                        addPatient();
                        break;

                    case 2:
                        viewPatients();
                        break;

                    case 3:
                        addDoctor();
                        break;

                    case 4:
                        viewDoctors();
                        break;

                    case 5:
                        bookAppointment();
                        break;

                    case 6:
                        viewAppointments();
                        break;

                    case 7:
                        deletePatient();
                        break;

                    case 8:
                        System.out.println("Thank You!");
                        con.close();
                        System.exit(0);

                    default:
                        System.out.println("Invalid Choice!");
                }
            }

        } catch (Exception e) {
            System.out.println(e);
        }
    }

    // Add Patient
    public static void addPatient() {

        try {

            sc.nextLine();

            System.out.print("Enter Patient Name: ");
            String name = sc.nextLine();

            System.out.print("Enter Age: ");
            int age = sc.nextInt();

            sc.nextLine();

            System.out.print("Enter Disease: ");
            String disease = sc.nextLine();

            String query = "INSERT INTO patients(name, age, disease) VALUES(?,?,?)";

            PreparedStatement ps = con.prepareStatement(query);

            ps.setString(1, name);
            ps.setInt(2, age);
            ps.setString(3, disease);

            int rows = ps.executeUpdate();

            if (rows > 0) {
                System.out.println("Patient Added Successfully!");
            }

        } catch (Exception e) {
            System.out.println(e);
        }
    }

    // View Patients
    public static void viewPatients() {

        try {

            String query = "SELECT * FROM patients";

            Statement st = con.createStatement();

            ResultSet rs = st.executeQuery(query);

            System.out.println("\n--------------------------------------");
            System.out.println("PATIENT RECORDS");
            System.out.println("--------------------------------------");

            while (rs.next()) {

                System.out.println(
                        "ID: " + rs.getInt("id") +
                        " | Name: " + rs.getString("name") +
                        " | Age: " + rs.getInt("age") +
                        " | Disease: " + rs.getString("disease")
                );
            }

        } catch (Exception e) {
            System.out.println(e);
        }
    }

    // Add Doctor
    public static void addDoctor() {

        try {

            sc.nextLine();

            System.out.print("Enter Doctor Name: ");
            String name = sc.nextLine();

            System.out.print("Enter Specialization: ");
            String specialization = sc.nextLine();

            String query = "INSERT INTO doctors(name, specialization) VALUES(?,?)";

            PreparedStatement ps = con.prepareStatement(query);

            ps.setString(1, name);
            ps.setString(2, specialization);

            int rows = ps.executeUpdate();

            if (rows > 0) {
                System.out.println("Doctor Added Successfully!");
            }

        } catch (Exception e) {
            System.out.println(e);
        }
    }

    // View Doctors
    public static void viewDoctors() {

        try {

            String query = "SELECT * FROM doctors";

            Statement st = con.createStatement();

            ResultSet rs = st.executeQuery(query);

            System.out.println("\n--------------------------------------");
            System.out.println("DOCTOR RECORDS");
            System.out.println("--------------------------------------");

            while (rs.next()) {

                System.out.println(
                        "ID: " + rs.getInt("id") +
                        " | Name: " + rs.getString("name") +
                        " | Specialization: " + rs.getString("specialization")
                );
            }

        } catch (Exception e) {
            System.out.println(e);
        }
    }

    // Book Appointment
    public static void bookAppointment() {

        try {

            System.out.print("Enter Patient ID: ");
            int patientId = sc.nextInt();

            System.out.print("Enter Doctor ID: ");
            int doctorId = sc.nextInt();

            sc.nextLine();

            System.out.print("Enter Appointment Date (YYYY-MM-DD): ");
            String date = sc.nextLine();

            String query =
                    "INSERT INTO appointments(patient_id, doctor_id, appointment_date) VALUES(?,?,?)";

            PreparedStatement ps = con.prepareStatement(query);

            ps.setInt(1, patientId);
            ps.setInt(2, doctorId);
            ps.setString(3, date);

            int rows = ps.executeUpdate();

            if (rows > 0) {
                System.out.println("Appointment Booked Successfully!");
            }

        } catch (Exception e) {
            System.out.println(e);
        }
    }

    // View Appointments
    public static void viewAppointments() {

        try {

            String query =
                    "SELECT a.id, p.name AS patient_name, d.name AS doctor_name, a.appointment_date " +
                    "FROM appointments a " +
                    "JOIN patients p ON a.patient_id = p.id " +
                    "JOIN doctors d ON a.doctor_id = d.id";

            Statement st = con.createStatement();

            ResultSet rs = st.executeQuery(query);

            System.out.println("\n--------------------------------------");
            System.out.println("APPOINTMENT RECORDS");
            System.out.println("--------------------------------------");

            while (rs.next()) {

                System.out.println(
                        "Appointment ID: " + rs.getInt("id") +
                        " | Patient: " + rs.getString("patient_name") +
                        " | Doctor: " + rs.getString("doctor_name") +
                        " | Date: " + rs.getString("appointment_date")
                );
            }

        } catch (Exception e) {
            System.out.println(e);
        }
    }

    // Delete Patient
    public static void deletePatient() {

        try {

            System.out.print("Enter Patient ID to Delete: ");
            int id = sc.nextInt();

            String query = "DELETE FROM patients WHERE id=?";

            PreparedStatement ps = con.prepareStatement(query);

            ps.setInt(1, id);

            int rows = ps.executeUpdate();

            if (rows > 0) {
                System.out.println("Patient Deleted Successfully!");
            } else {
                System.out.println("Patient Not Found!");
            }

        } catch (Exception e) {
            System.out.println(e);
        }
    }
}

/*
========================================================
MYSQL DATABASE SETUP
========================================================

CREATE DATABASE hospital_db;

USE hospital_db;

CREATE TABLE patients(
    id INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(100),
    age INT,
    disease VARCHAR(100)
);

CREATE TABLE doctors(
    id INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(100),
    specialization VARCHAR(100)
);

CREATE TABLE appointments(
    id INT PRIMARY KEY AUTO_INCREMENT,
    patient_id INT,
    doctor_id INT,
    appointment_date DATE,
    FOREIGN KEY(patient_id) REFERENCES patients(id),
    FOREIGN KEY(doctor_id) REFERENCES doctors(id)
);

========================================================
JDBC DRIVER
========================================================

Download MySQL JDBC Driver:
mysql-connector-j.jar

Add it to your project libraries.

========================================================
FEATURES
========================================================

✔ Add Patient
✔ View Patients
✔ Add Doctor
✔ View Doctors
✔ Book Appointment
✔ View Appointments
✔ Delete Patient
✔ JDBC Connectivity
✔ MySQL Database Integration

========================================================
*/
