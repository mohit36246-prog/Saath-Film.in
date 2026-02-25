<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Book Your Event | Saath Films.In</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>
    <div class="booking-container">
        <header class="form-header">
            <div class="logo">
                <h1>Saath Films.In</h1>
                <p class="tagline">Capturing Life's Beautiful Moments</p>
            </div>
        </header>

        <form id="bookingForm" class="booking-form" action="submit-booking.php" method="POST">
            <!-- Event Details Section -->
            <section class="form-section">
                <h2>Event Details</h2>
                <div class="form-group">
                    <label for="eventType">Select Program</label>
                    <select id="eventType" name="eventType" required>
                        <option value="" disabled selected>Choose your event type</option>
                        <option value="Mehandi">Mehandi Ceremony</option>
                        <option value="Haldi">Haldi Function</option>
                        <option value="Wedding">Wedding Celebration</option>
                    </select>
                </div>
            </section>

            <!-- Duration Section -->
            <section class="form-section">
                <h2>Coverage Duration</h2>
                <div class="duration-options">
                    <label class="duration-card">
                        <input type="radio" name="duration" value="1 Day" required>
                        <span class="duration-content">
                            <span class="duration-value">1 Day</span>
                            <span class="duration-desc">Single day coverage</span>
                        </span>
                    </label>
                    <label class="duration-card">
                        <input type="radio" name="duration" value="2 Days">
                        <span class="duration-content">
                            <span class="duration-value">2 Days</span>
                            <span class="duration-desc">Extended coverage</span>
                        </span>
                    </label>
                    <label class="duration-card">
                        <input type="radio" name="duration" value="3 Days">
                        <span class="duration-content">
                            <span class="duration-value">3 Days</span>
                            <span class="duration-desc">Complete event coverage</span>
                        </span>
                    </label>
                </div>
            </section>

            <!-- Packages Section -->
            <section class="form-section">
                <h2>Select Package</h2>
                <div class="package-options">
                    <label class="package-card">
                        <input type="radio" name="package" value="Silver" required>
                        <div class="package-content">
                            <span class="package-name">Silver</span>
                            <span class="package-price">Essential Coverage</span>
                            <ul class="package-features">
                                <li>Professional Photography</li>
                                <li>Digital Gallery</li>
                                <li>Same-day Previews</li>
                            </ul>
                        </div>
                    </label>
                    <label class="package-card">
                        <input type="radio" name="package" value="Gold">
                        <div class="package-content">
                            <span class="package-name">Gold</span>
                            <span class="package-price">Premium Experience</span>
                            <ul class="package-features">
                                <li>Photography + Videography</li>
                                <li>Premium Photo Album</li>
                                <li>Drone Shots Included</li>
                            </ul>
                        </div>
                    </label>
                    <label class="package-card">
                        <input type="radio" name="package" value="Platinum">
                        <div class="package-content">
                            <span class="package-name">Platinum</span>
                            <span class="package-price">Ultimate Package</span>
                            <ul class="package-features">
                                <li>Full Team Coverage</li>
                                <li>Cinematic Films</li>
                                <li>Parent Albums + USB</li>
                            </ul>
                        </div>
                    </label>
                </div>
            </section>

            <!-- Client Information Section -->
            <section class="form-section">
                <h2>Your Information</h2>
                <div class="form-row">
                    <div class="form-group">
                        <label for="clientName">Full Name</label>
                        <input type="text" id="clientName" name="clientName" placeholder="Enter your name" required>
                    </div>
                    <div class="form-group">
                        <label for="clientMobile">Mobile Number</label>
                        <input type="tel" id="clientMobile" name="clientMobile" placeholder="+91 XXXXX XXXXX" pattern="[0-9]{10}" title="Please enter a valid 10-digit mobile number" required>
                    </div>
                </div>
                <div class="form-group">
                    <label for="clientEmail">Email Address (Optional)</label>
                    <input type="email" id="clientEmail" name="clientEmail" placeholder="your@email.com">
                </div>
                <div class="form-group">
                    <label for="eventDate">Event Date</label>
                    <input type="date" id="eventDate" name="eventDate" required>
                </div>
                <div class="form-group">
                    <label for="additionalNotes">Additional Notes</label>
                    <textarea id="additionalNotes" name="additionalNotes" rows="3" placeholder="Any special requirements or details..."></textarea>
                </div>
            </section>

            <!-- Submit Button -->
            <div class="form-actions">
                <button type="submit" class="submit-btn">
                    <span class="btn-text">Submit Booking Request</span>
                    <span class="btn-icon">→</span>
                </button>
            </div>
        </form>

        <footer class="form-footer">
            <p>Need immediate assistance? Call us directly: <strong>+91 XXXXX XXXXX</strong></p>
            <p class="copyright">© 2025 Saath Films.In. All rights reserved.</p>
        </footer>
    </div>

    <script src="script.js"></script>
</body>
</html>
