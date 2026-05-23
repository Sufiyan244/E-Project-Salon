# E-Project-Salon
E-Project Salon








I am giving you code of my live website's register.php so you have redesign this code for localhost according to database structure and I am also giving you database structure:


This is my PHP code:

<?php
include 'header.php';
include 'dbconnect.php';

// require 'vendor/autoload.php';

use PHPMailer\PHPMailer\PHPMailer;
use PHPMailer\PHPMailer\Exception;

/* =========================
   SEND OTP FUNCTION
========================= */

function sendOTP($email, $otp)
{
    $mail = new PHPMailer(true);

    try {
        $mail->isSMTP();
        $mail->Host = 'smtp.example.com'; // change if real SMTP
        $mail->SMTPAuth = true;
        $mail->Username = 'your_email@example.com';
        $mail->Password = 'your_email_password';
        $mail->SMTPSecure = 'ssl';
        $mail->Port = 465;

        $mail->setFrom('your_email@example.com', 'Glamour Salon');
        $mail->addAddress($email);

        $mail->isHTML(true);
        $mail->Subject = 'OTP Verification - Glamour Salon';
        $mail->Body = "Your OTP is: <b>$otp</b>. It will expire in 10 minutes.";

        return $mail->send();
    } catch (Exception $e) {
        return false;
    }
}

/* =========================
   REGISTER LOGIC
========================= */
if ($_SERVER['REQUEST_METHOD'] === 'POST' && isset($_POST['register'])) {

    $first_name = $_POST['first_name'];
    $last_name  = $_POST['last_name'];
    $email      = $_POST['email'];
    $password   = password_hash($_POST['password'], PASSWORD_DEFAULT);
    $telephone  = $_POST['telephone'];

    try {

        // Check user already exists
        $stmt = $pdo->prepare("SELECT * FROM users WHERE email = ?");
        $stmt->execute([$email]);

        if ($stmt->rowCount() > 0) {
            $message = "Email already exists!";
            $message_type = "danger";
        } else {

            // OTP generate
            $otp = rand(100000, 999999);
            $expiry = date('Y-m-d H:i:s', strtotime('+10 minutes'));

            // check otp table
            $check = $pdo->prepare("SELECT * FROM user_otp WHERE email = ?");
            $check->execute([$email]);

            if ($check->rowCount() > 0) {

                $update = $pdo->prepare("
                    UPDATE user_otp 
                    SET first_name=?, last_name=?, password=?, telephone=?, otp_code=?, otp_expiry=?
                    WHERE email=?
                ");

                $update->execute([
                    $first_name,
                    $last_name,
                    $password,
                    $telephone,
                    $otp,
                    $expiry,
                    $email
                ]);
            } else {

                $insert = $pdo->prepare("
                    INSERT INTO user_otp 
                    (first_name, last_name, email, password, telephone, otp_code, otp_expiry)
                    VALUES (?, ?, ?, ?, ?, ?, ?)
                ");

                $insert->execute([
                    $first_name,
                    $last_name,
                    $email,
                    $password,
                    $telephone,
                    $otp,
                    $expiry
                ]);
            }

            // Send OTP
            if (sendOTP($email, $otp)) {
                echo "<script>
                        alert('OTP sent to your email');
                        window.location.href='verify.php?email=$email';
                      </script>";
                exit;
            } else {
                $message = "OTP send failed!";
                $message_type = "danger";
            }
        }
    } catch (Exception $e) {
        $message = "Error: " . $e->getMessage();
        $message_type = "danger";
    }
}
?>

<!-- =========================
     HTML FORM
========================= -->


<section class="breadcrumbs-area ptb-50">
    <div class="container">
        <div class="row">
            <div class="col-12 text-center">
                <div class="breadcrumbs">
                    <h2 class="page-title">Sign UP</h2>
                    <ul>
                        <li><a class="active" href="index.php">Home</a></li>
                        <li>Sign UP</li>
                    </ul>
                </div>
            </div>
        </div>
    </div>
</section>

<section class="register-area ptb-90 mt-0">
    <div class="container">
        <div class="row justify-content-center">
            <div class="col-md-6 card pt-5 pb-3">

                <?php if (isset($message)): ?>
                    <div class="alert alert-<?= $message_type ?>">
                        <?= $message ?>
                    </div>
                <?php endif; ?>

                <form method="POST">

                    <input type="text" name="first_name" placeholder="First Name" required class="form-control"><br>

                    <input type="text" name="last_name" placeholder="Last Name" required class="form-control"><br>

                    <input type="email" name="email" placeholder="Email" required class="form-control"><br>

                    <input type="password" name="password" placeholder="Password" required class="form-control"><br>

                    <input type="tel" name="telephone" placeholder="Phone" required class="form-control"><br>

                    <button type="submit" name="register" class="btn btn-primary ce5 btn-large mb-10">Register</button>

                </form>

            </div>
        </div>
    </div>
</section>

<style>
    .form-control {
        padding: 12px;
        font-size: 16px;
        border: 1px solid #000000;
        border-radius: 4px;
        margin-bottom: 20px;
    }

    .btn-primary {
        border: none;
        padding: 12px;
        font-size: 20px;
        width: 100%;
        height: 45px;
    }

    .alert {
        padding: 15px;
        margin-bottom: 20px;
        border-radius: 4px;
    }
</style>

<?php include 'footer.php'; ?>
  

this is my database table structure:

CREATE DATABASE salon_db;

USE salon_db;

CREATE TABLE users (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    lastName VARCHAR(100) NOT NULL,
    email VARCHAR(150) NOT NULL UNIQUE,
    password VARCHAR(255) NOT NULL,
    telephone VARCHAR(20),
    fax VARCHAR(20),
    address TEXT,
    city VARCHAR(100),
    country VARCHAR(100),
    postal_code VARCHAR(20),
    role ENUM('admin', 'staff', 'user') DEFAULT 'user',
    specialization VARCHAR(100),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP 
        ON UPDATE CURRENT_TIMESTAMP
);










according to my database table give me table structure of it and my database name salon_db
