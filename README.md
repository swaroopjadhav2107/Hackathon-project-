<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>ScholarsElite - Helping Students Overcome Financial Barriers</title>
    <!-- Load Tailwind CSS via CDN for modern responsiveness -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Load FontAwesome for icons -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0-beta3/css/all.min.css">
    
    <style>
        /* Custom Styles based on Requirements */
        :root {
            --color-primary: #dc2626; /* Deep Red (instead of Blue #1A73E8) */
            --color-secondary: #000000; /* Black (Background specified as White, but using this for text/accents) */
            --color-accent: #e5e7eb; /* Light Gray/Violet (Using Tailwind gray-200 for consistency) */
        }
        
        body {
            /* Using Times New Roman for body text */
            font-family: 'Times New Roman', Times, serif; 
            background-color: var(--color-white);
            color: var(--color-secondary);
        }
        /* Custom font for headings (Times New Roman bold) */
        .font-heading {
            font-family: 'Times New Roman', Times, serif;
            font-weight: 900;
        }

        .text-primary { color: var(--color-primary); }
        .bg-primary { background-color: var(--color-primary); }
        .bg-accent { background-color: var(--color-accent); }
        
        .btn-primary {
            background-color: var(--color-primary);
            transition: all 0.3s ease;
        }
        /* Hover effect: slightly dark red */
        .btn-primary:hover {
            background-color: #b91c1c; 
            box-shadow: 0 4px 12px rgba(220, 38, 38, 0.4);
        }
        /* Button Style */
        .btn {
            border-radius: 0.5rem; /* Rounded corners */
            font-weight: bold;
            padding: 1rem 2rem;
            display: inline-block;
            text-align: center;
        }
        /* Scroll offset for fixed header navigation */
        section {
            padding-top: 6rem; 
            margin-top: -6rem;
        }
    </style>
</head>
<body class="text-gray-900">

    <!-- Navbar/Header -->
    <header class="sticky top-0 z-50 bg-white shadow-lg">
        <nav class="container mx-auto px-4 py-4 flex justify-between items-center">
            <a href="#home" class="text-3xl font-heading font-extrabold text-primary">ScholarsElite</a>
            <div class="space-x-4 flex items-center">
                <a href="#home" class="hover:text-primary transition duration-300 hidden sm:inline">Home</a>
                <a href="#scholarships" class="hover:text-primary transition duration-300 hidden sm:inline">Scholarships</a>
                <a href="#fee-support" class="hover:text-primary transition duration-300 hidden sm:inline">Fee Support</a>
                <a href="#contact" class="hover:text-primary transition duration-300 hidden sm:inline">Contact</a>
                <!-- Mobile CTA Button -->
                <a href="#fee-support" class="sm:hidden btn-primary text-white px-4 py-2 rounded-full text-sm shadow-md">Get Aid</a>
            </div>
        </nav>
    </header>

    <!-- Home Page (Hero Section) -->
    <section id="home" class="pt-24 pb-16 md:pt-32 md:pb-24 bg-accent">
        <div class="container mx-auto px-4 text-center">
            <h1 class="font-heading text-4xl sm:text-5xl md:text-6xl font-bold mb-4 leading-tight">
                Helping Students Overcome Financial Barriers in Education
            </h1>
            <p class="text-lg md:text-xl text-gray-700 max-w-3xl mx-auto mb-8">
                The high cost of education shouldn't dictate your future. We connect bright, deserving students with financial support.
            </p>
            <p class="text-md text-gray-600 max-w-4xl mx-auto mb-10">
                Our solution is simple: High-earning corporate professionals ($10 \text{ lakhs}$+ packages) sponsor student fees and scholarships directly, ensuring your academic journey is uninterrupted.
            </p>

            <!-- Call-to-Action Buttons -->
            <div class="flex flex-col sm:flex-row justify-center space-y-4 sm:space-y-0 sm:space-x-6">
                <a href="#scholarships" class="btn btn-primary text-white shadow-xl transform hover:scale-[1.02] transition duration-300">
                    <i class="fas fa-search-dollar mr-2"></i> Find Scholarships
                </a>
                <a href="#fee-support" class="btn bg-white text-primary border-2 border-primary shadow-xl hover:bg-red-50 transform hover:scale-[1.02] transition duration-300">
                    <i class="fas fa-hand-holding-usd mr-2"></i> Request Fee Support
                </a>
            </div>
        </div>
    </section>

    <!-- Impact Statistics Section (Optional Feature) -->
    <section id="impact" class="py-16 bg-white">
        <div class="container mx-auto px-4">
            <h2 class="font-heading text-4xl font-bold text-center mb-12 text-gray-900" style="font-size: 28px;">Our Impact & Trust</h2>
            <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
                <!-- Stat 1 -->
                <div class="bg-accent p-6 rounded-xl text-center shadow-lg">
                    <i class="fas fa-rupee-sign text-4xl text-primary mb-3"></i>
                    <p class="text-4xl font-extrabold text-primary mb-2">₹1.5 Cr</p>
                    <p class="text-gray-700 font-semibold">Funds Raised</p>
                </div>
                <!-- Stat 2 -->
                <div class="bg-accent p-6 rounded-xl text-center shadow-lg">
                    <i class="fas fa-graduation-cap text-4xl text-primary mb-3"></i>
                    <p class="text-4xl font-extrabold text-primary mb-2">500+</p>
                    <p class="text-gray-700 font-semibold">Students on Path</p>
                </div>
                <!-- Stat 3 -->
                <div class="bg-accent p-6 rounded-xl text-center shadow-lg">
                    <i class="fas fa-briefcase text-4xl text-primary mb-3"></i>
                    <p class="text-4xl font-extrabold text-primary mb-2">30+</p>
                    <p class="text-gray-700 font-semibold">Sponsoring Employees</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Scholarships Page -->
    <section id="scholarships" class="py-16 bg-accent">
        <div class="container mx-auto px-4">
            <h2 class="font-heading text-4xl font-bold text-center mb-12 text-gray-900" style="font-size: 28px;">Available Scholarship Programs</h2>

            <!-- Scholarship Cards Grid -->
            <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">

                <!-- Scholarship 1: Engineering Scholars -->
                <div class="bg-white p-6 rounded-xl shadow-lg border-t-4 border-primary hover:shadow-2xl transition duration-300">
                    <h3 class="font-heading text-2xl font-bold mb-3 text-gray-900">Tech Elite Engineering Fund</h3>
                    <ul class="space-y-3 text-gray-700 text-base">
                        <li class="flex items-center"><i class="fas fa-user-graduate text-primary mr-3"></i> <strong>Eligibility:</strong> 1st Year B.Tech Students</li>
                        <li class="flex items-center"><i class="fas fa-money-check-alt text-primary mr-3"></i> <strong>Amount:</strong> ₹75,000 / year</li>
                        <li class="flex items-center"><i class="fas fa-calendar-alt text-primary mr-3"></i> <strong>Deadline:</strong> July 25, 2025</li>
                    </ul>
                    <a href="https://ext-link.org/apply_tech" target="_blank" class="bg-green-600 btn text-white font-semibold mt-6 block text-center py-3 hover:bg-green-700 transition duration-300">
                        <i class="fas fa-external-link-alt mr-2"></i> Apply Now
                    </a>
                </div>

                <!-- Scholarship 2: Women in STEM -->
                <div class="bg-white p-6 rounded-xl shadow-lg border-t-4 border-primary hover:shadow-2xl transition duration-300">
                    <h3 class="font-heading text-2xl font-bold mb-3 text-gray-900">Gender Equality STEM Grant</h3>
                    <ul class="space-y-3 text-gray-700 text-base">
                        <li class="flex items-center"><i class="fas fa-user-graduate text-primary mr-3"></i> <strong>Eligibility:</strong> Female Students, Class 9-12</li>
                        <li class="flex items-center"><i class="fas fa-money-check-alt text-primary mr-3"></i> <strong>Amount:</strong> ₹40,000 one-time</li>
                        <li class="flex items-center"><i class="fas fa-calendar-alt text-primary mr-3"></i> <strong>Deadline:</strong> September 10, 2025</li>
                    </ul>
                    <a href="https://ext-link.org/apply_women" target="_blank" class="bg-green-600 btn text-white font-semibold mt-6 block text-center py-3 hover:bg-green-700 transition duration-300">
                        <i class="fas fa-external-link-alt mr-2"></i> Apply Now
                    </a>
                </div>

                <!-- Scholarship 3: General Merit Aid -->
                <div class="bg-white p-6 rounded-xl shadow-lg border-t-4 border-primary hover:shadow-2xl transition duration-300">
                    <h3 class="font-heading text-2xl font-bold mb-3 text-gray-900">General Academic Excellence</h3>
                    <ul class="space-y-3 text-gray-700 text-base">
                        <li class="flex items-center"><i class="fas fa-user-graduate text-primary mr-3"></i> <strong>Eligibility:</strong> All Undergraduate Streams</li>
                        <li class="flex items-center"><i class="fas fa-money-check-alt text-primary mr-3"></i> <strong>Amount:</strong> Up to ₹50,000</li>
                        <li class="flex items-center"><i class="fas fa-calendar-alt text-primary mr-3"></i> <strong>Deadline:</strong> Rolling Applications</li>
                    </ul>
                    <a href="https://ext-link.org/apply_general" target="_blank" class="bg-green-600 btn text-white font-semibold mt-6 block text-center py-3 hover:bg-green-700 transition duration-300">
                        <i class="fas fa-external-link-alt mr-2"></i> Apply Now
                    </a>
                </div>

            </div>
        </div>
    </section>

    <!-- Fee Support Request Page -->
    <section id="fee-support" class="py-16 bg-white">
        <div class="container mx-auto px-4 max-w-3xl">
            <h2 class="font-heading text-4xl font-bold text-center mb-4 text-gray-900" style="font-size: 28px;">Direct Fee Support Request Form</h2>
            <p class="text-center text-lg text-gray-600 mb-10">This form collects the necessary financial data to match you securely and confidentially with a corporate sponsor.</p>

            <!-- Fee Support Form (Simulating Google Form Submission/Data Collection) -->
            <form id="feeSupportForm" class="bg-accent p-8 rounded-xl shadow-2xl">
                <div class="space-y-6">

                    <!-- Personal & Educational Information -->
                    <div>
                        <label for="name" class="block text-sm font-semibold text-gray-700 mb-1">Full Name</label>
                        <input type="text" id="name" name="name" required class="w-full p-3 border border-gray-300 rounded-lg focus:ring-primary focus:border-primary transition duration-150">
                    </div>

                    <div>
                        <label for="school" class="block text-sm font-semibold text-gray-700 mb-1">School/College Name</label>
                        <input type="text" id="school" name="school" required class="w-full p-3 border border-gray-300 rounded-lg focus:ring-primary focus:border-primary transition duration-150">
                    </div>

                    <div class="grid grid-cols-1 sm:grid-cols-2 gap-6">
                        <div>
                            <label for="class_year" class="block text-sm font-semibold text-gray-700 mb-1">Class/Year of Study</label>
                            <input type="text" id="class_year" name="class_year" required class="w-full p-3 border border-gray-300 rounded-lg focus:ring-primary focus:border-primary transition duration-150">
                        </div>
                        <div>
                            <label for="contact" class="block text-sm font-semibold text-gray-700 mb-1">Contact Email/Phone</label>
                            <input type="text" id="contact" name="contact" required class="w-full p-3 border border-gray-300 rounded-lg focus:ring-primary focus:border-primary transition duration-150">
                        </div>
                    </div>

                    <!-- Financial Information (CRITICAL) -->
                    <div>
                        <label for="income" class="block text-sm font-bold text-primary mb-1">Family Annual Income (₹) <span class="text-xs text-gray-500">(Mandatory)</span></label>
                        <input type="number" id="income" name="income" required class="w-full p-3 border-2 border-primary rounded-lg focus:ring-primary focus:border-primary transition duration-150" placeholder="e.g., 250000">
                    </div>

                    <div>
                        <label for="reason" class="block text-sm font-bold text-primary mb-1">Reason for Support & Fee Details</label>
                        <textarea id="reason" name="reason" rows="4" required class="w-full p-3 border-2 border-primary rounded-lg focus:ring-primary focus:border-primary transition duration-150" placeholder="Please detail your financial conditions and the specific fee amount needed (e.g., '₹50,000 for semester tuition')."></textarea>
                    </div>

                    <!-- Document Upload (Simulated) -->
                    <div>
                        <label for="documents" class="block text-sm font-semibold text-gray-700 mb-1">Upload Supporting Documents (Optional)</label>
                        <input type="file" id="documents" name="documents" class="w-full p-3 bg-white border border-gray-300 rounded-lg">
                        <p class="text-xs text-gray-500 mt-1">Proof of income, fee structure, or school communication helps expedite review.</p>
                    </div>

                    <!-- Submission Button and Message Box -->
                    <button type="submit" class="btn btn-primary text-white w-full shadow-xl mt-4">
                        <i class="fas fa-check-circle mr-2"></i> Submit Confidential Request
                    </button>
                    <div id="messageBox" class="mt-4 p-3 rounded-lg text-center font-medium hidden" role="alert"></div>

                </div>
            </form>
        </div>
    </section>

    <!-- Contact Section -->
    <section id="contact" class="py-16 bg-accent">
        <div class="container mx-auto px-4 max-w-2xl text-center">
            <h2 class="font-heading text-4xl font-bold mb-4 text-gray-900" style="font-size: 28px;">Contact ScholarsElite</h2>
            <p class="text-lg text-gray-700 mb-8">If you are a potential sponsor or have specific inquiries, please reach out to us.</p>

            <div class="space-y-4 text-left inline-block">
                <p class="text-gray-800 flex items-center text-lg">
                    <i class="fas fa-envelope text-primary w-6 h-6 mr-3"></i>
                    <strong>Support:</strong> <a href="mailto:support@scholarselite.org" class="text-primary hover:underline">support@scholarselite.org</a>
                </p>
                <p class="text-gray-800 flex items-center text-lg">
                    <i class="fas fa-phone-alt text-primary w-6 h-6 mr-3"></i>
                    <strong>Admin:</strong> +91 98765 43210
                </p>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer class="bg-gray-900 text-white py-6">
        <div class="container mx-auto px-4 text-center text-sm">
            &copy; 2025 ScholarsElite | Empowering Education Through Sponsorship.
        </div>
    </footer>

    <!-- JavaScript for Form Submission Simulation -->
    <script>
        document.getElementById('feeSupportForm').addEventListener('submit', function(event) {
            event.preventDefault();
            
            const form = event.target;
            const formData = new FormData(form);
            const data = Object.fromEntries(formData.entries());
            const messageBox = document.getElementById('messageBox');
            
            // --- Log Critical Data to Console for Hackathon Proof ---
            console.log("--- ScholarsElite Request Submitted ---");
            console.log("Student Name:", data.name);
            console.log("School/College:", data.school);
            console.log("Family Annual Income (INR):", data.income);
            console.log("REASON FOR SUPPORT (Detail):", data.reason);
            
            // Simulate processing and show success message
            messageBox.textContent = 'Thank you! Your request has been securely logged and will be reviewed by our team for sponsor matching within 48 hours.';
            messageBox.classList.remove('hidden', 'bg-red-100', 'text-red-700');
            messageBox.classList.add('bg-green-100', 'text-green-700');

            // Reset the form after a short delay
            setTimeout(() => {
                form.reset();
                messageBox.classList.add('hidden');
            }, 5000); 
        });
    </script>
</body>
</html>

