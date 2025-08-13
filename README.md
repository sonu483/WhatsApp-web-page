<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>WhatsApp Contact Form</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }
        
        body {
            background: linear-gradient(135deg, #128C7E, #075E54);
            min-height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
            padding: 20px;
        }
        
        .container {
            max-width: 800px;
            width: 100%;
            background: white;
            border-radius: 15px;
            box-shadow: 0 15px 30px rgba(0, 0, 0, 0.3);
            overflow: hidden;
            display: flex;
            flex-direction: column;
        }
        
        header {
            background: #25D366;
            color: white;
            padding: 25px;
            text-align: center;
            position: relative;
        }
        
        header h1 {
            font-size: 2.2rem;
            margin-bottom: 10px;
        }
        
        header p {
            font-size: 1.1rem;
            opacity: 0.9;
        }
        
        .whatsapp-icon {
            position: absolute;
            top: -30px;
            right: 30px;
            background: white;
            width: 70px;
            height: 70px;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.2);
        }
        
        .whatsapp-icon i {
            font-size: 40px;
            color: #25D366;
        }
        
        .content {
            display: flex;
            flex-wrap: wrap;
        }
        
        .form-container {
            flex: 1;
            min-width: 300px;
            padding: 30px;
        }
        
        .info-container {
            flex: 1;
            min-width: 300px;
            background: #f5f5f5;
            padding: 30px;
            display: flex;
            flex-direction: column;
            justify-content: center;
        }
        
        .form-group {
            margin-bottom: 20px;
        }
        
        label {
            display: block;
            margin-bottom: 8px;
            font-weight: 600;
            color: #333;
        }
        
        input, select, textarea {
            width: 100%;
            padding: 14px;
            border: 2px solid #ddd;
            border-radius: 8px;
            font-size: 16px;
            transition: border-color 0.3s;
        }
        
        input:focus, select:focus, textarea:focus {
            border-color: #25D366;
            outline: none;
        }
        
        textarea {
            height: 120px;
            resize: vertical;
        }
        
        button {
            background: #25D366;
            color: white;
            border: none;
            padding: 15px 25px;
            border-radius: 8px;
            font-size: 18px;
            font-weight: 600;
            cursor: pointer;
            width: 100%;
            transition: background 0.3s;
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 10px;
        }
        
        button:hover {
            background: #128C7E;
        }
        
        button i {
            font-size: 24px;
        }
        
        .info-item {
            display: flex;
            align-items: flex-start;
            margin-bottom: 25px;
        }
        
        .info-icon {
            background: #25D366;
            color: white;
            width: 45px;
            height: 45px;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 20px;
            margin-right: 15px;
            flex-shrink: 0;
        }
        
        .info-text h3 {
            margin-bottom: 5px;
            color: #333;
        }
        
        .info-text p, .info-text a {
            color: #666;
            text-decoration: none;
            transition: color 0.3s;
        }
        
        .info-text a:hover {
            color: #25D366;
        }
        
        .benefits {
            margin-top: 20px;
            padding: 20px;
            background: #f0f7f4;
            border-radius: 8px;
        }
        
        .benefits h3 {
            color: #128C7E;
            margin-bottom: 15px;
            display: flex;
            align-items: center;
            gap: 10px;
        }
        
        .benefits ul {
            list-style-type: none;
            padding-left: 20px;
        }
        
        .benefits li {
            margin-bottom: 12px;
            position: relative;
            padding-left: 30px;
        }
        
        .benefits li:before {
            content: "✓";
            color: #25D366;
            font-weight: bold;
            position: absolute;
            left: 0;
        }
        
        footer {
            background: #075E54;
            color: white;
            text-align: center;
            padding: 15px;
            font-size: 0.9rem;
        }
        
        @media (max-width: 768px) {
            .content {
                flex-direction: column;
            }
            
            .whatsapp-icon {
                top: -25px;
                right: 20px;
                width: 60px;
                height: 60px;
            }
            
            .whatsapp-icon i {
                margin-top: 20px;
                font-size: 30px;
            }
        }
        
        .success-message {
            background: #d4edda;
            color: #155724;
            padding: 15px;
            border-radius: 8px;
            margin-top: 20px;
            display: none;
        }
    </style>
</head>
<body>
    <div class="container">
        <header>
            <div class="whatsapp-icon">
                <i class="fab fa-whatsapp"></i>
            </div>
            <h1>Contact Us WhatsApp</h1>
            <p>Get instant responses to your inquiries</p>
        </header>
        
        <div class="content">
            <div class="form-container">
                <form id="whatsappForm">
                    <div class="form-group">
                        <label for="name">Your Name</label>
                        <input type="text" id="name" placeholder="Enter your name" required>
                    </div>
                    
                    <div class="form-group">
                        <label for="phone">Phone Number</label>
                        <input type="tel" id="phone" placeholder="Enter your WhatsApp number" required>
                    </div>
                    
                    <div class="form-group">
                        <label for="email">Email (Optional)</label>
                        <input type="email" id="email" placeholder="Enter your email">
                    </div>
                    
                    <div class="form-group">
                        <label for="subject">Subject</label>
                        <select id="subject" required>
                            <option value="" disabled selected>Select an inquiry type</option>
                            <option value="General Inquiry">General Inquiry</option>
                            <option value="Product Support">Product Support</option>
                            <option value="Billing Question">Billing Question</option>
                            <option value="Technical Issue">Technical Issue</option>
                            <option value="Feedback">Feedback</option>
                            <option value="Other">Other</option>
                        </select>
                    </div>
                    
                    <div class="form-group">
                        <label for="message">Your Message</label>
                        <textarea id="message" placeholder="Type your message here..." required></textarea>
                    </div>
                    
                    <button type="submit">
                        <i class="fab fa-whatsapp"></i> Send via WhatsApp
                    </button>
                    
                    <div class="success-message" id="successMessage">
                        <strong>Success!</strong> Your message is ready to be sent via WhatsApp.
                    </div>
                </form>
            </div>
            
            <div class="info-container">
                <div class="info-item">
                    <div class="info-icon">
                        <i class="fas fa-phone-alt"></i>
                    </div>
                    <div class="info-text">
                        <h3>Phone Support</h3>
                        <p>+91 8757463157</p>
                    </div>
                </div>
                
                <div class="info-item">
                    <div class="info-icon">
                        <i class="fas fa-envelope"></i>
                    </div>
                    <div class="info-text">
                        <h3>Email Us</h3>
                        <p>ksonukumar9876@gmail.com</p>
                    </div>
                </div>
                
                <div class="info-item">
                    <div class="info-icon">
                        <i class="fas fa-clock"></i>
                    </div>
                    <div class="info-text">
                        <h3>Working Hours</h3>
                        <p>Monday-Friday: 9am-6pm</p>
                        <p>Saturday: 10am-4pm</p>
                    </div>
                </div>
                
                <div class="info-item">
                    <div class="info-icon">
                        <i class="fas fa-map-marker-alt"></i>
                    </div>
                    <div class="info-text">
                        <h3>Our Location</h3>
                        <p><a href="https://maps.app.goo.gl/qsikqKSPMFSsbHfV8" target="_blank">View Our Location on Google Maps</a></p>
                        
                    </div>
                </div>
                
                <div class="benefits">
                    <h3><i class="fas fa-check-circle"></i> Why use WhatsApp?</h3>
                    <ul>
                        <li>Instant responses to your inquiries</li>
                        <li>Ability to share images and documents</li>
                        <li>End-to-end encryption for privacy</li>
                        <li>Convenient communication on the go</li>
                        <li>Read receipts and delivery notifications</li>
                    </ul>
                </div>
            </div>
        </div>
        
        <footer>
            <p>&copy; 2023 Contact Name. Cyber Hub City.</p>
        </footer>
    </div>

    <script>
        document.getElementById('whatsappForm').addEventListener('submit', function(e) {
            e.preventDefault();
            
            // Get form values
            const name = document.getElementById('name').value;
            const phone = document.getElementById('phone').value;
            const subject = document.getElementById('subject').value;
            const message = document.getElementById('message').value;
            

            const cleanedPhone = phone.replace(/\D/g, '');
            const fullMessage = `Hello! My name is ${name}.\n\nI'm contacting you regarding: *${subject}*\n\nMy message:\n${message}`;
            const encodedMessage = encodeURIComponent(fullMessage);   
            const whatsappUrl = `https://wa.me/${cleanedPhone}?text=${encodedMessage}`;
            
      
            window.open(whatsappUrl, '_blank');
            
           
            document.getElementById('successMessage').style.display = 'block';
            
            this.reset();
            
            setTimeout(() => {
                document.getElementById('successMessage').style.display = 'none';
            }, 5000);
        });
        
       
        document.getElementById('phone').addEventListener('input', function(e) {
            const input = e.target.value.replace(/\D/g, '').substring(0, 15);
            const formatted = formatPhoneNumber(input);
            e.target.value = formatted;
        });
        
        function formatPhoneNumber(value) {
            if (!value) return value;
            
            const phoneNumber = value.replace(/[^\d]/g, '');
            const phoneNumberLength = phoneNumber.length;
            
            if (phoneNumberLength < 4) return phoneNumber;
            if (phoneNumberLength < 7) {
                return `(${phoneNumber.slice(0, 3)}) ${phoneNumber.slice(3)}`;
            }
            return `(${phoneNumber.slice(0, 3)}) ${phoneNumber.slice(3, 6)}-${phoneNumber.slice(6, 10)}`;
        }
    </script>
</body>
</html>
