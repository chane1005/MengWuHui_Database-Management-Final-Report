# MengWuHui (萌物匯) — Database Management Final Report
### A Pet Adoption & Rehoming Platform

![MengWuHui Homepage](images/homepage.png)

A PHP/MySQL pet adoption and rehoming web platform (**MengWuHui**) featuring adopter pre-screening, adoption experience sharing, view-count tracking, password encryption (hashing), and a Flask-served TensorFlow pet recommendation system.

> **Demo Video:** [Watch the Group 5 MengWuHui Walkthrough](https://drive.google.com/file/d/1PlyVm-kHe8xRpgzHhrYddblZbIfxJJaj/view?usp=sharing)

---

## 1. Project Overview & Accomplishments

**MengWuHui** is a web platform dedicated to pet and animal adoption and rehoming. Beyond standard adoption listings for both individual rehomers and public shelters, we built an **adoption experience-sharing section** where adopters can post firsthand stories, photos, and insights. To protect user accounts, the platform implements **password encryption (hashing)** before storing credentials in the database. In addition, our team designed and illustrated the website logo from scratch, and all photographs used across the UI were taken by our team members.

---

## 2. Usefulness & Real-World Problems Solved

* **Privacy & Adopter Pre-Screening:** Existing adoption platforms (such as WePet) typically require prospective adopters to contact rehomers directly, exposing rehomers' personal contact information to any logged-in user and creating potential privacy or safety risks. We redesigned this workflow so interested adopters submit an adoption registration first; rehomers can then review applicant details (such as location and date of birth) to perform preliminary screening before sharing direct contact information.
* **Lowering Adoption Hesitation:** The adoption experience-sharing section allows prospective adopters to learn from real-world adoption stories, helping them prepare realistically and encouraging more people to consider adopting.
* **Guided Pet Matching:** Integrating a machine learning recommendation system helps users better understand which type of pet best suits their lifestyle and living environment.

---

## 3. EER Diagram & Relational Schema

### Entities & Relationships (from EER Diagram)

![EER Diagram](images/ER_diagram.png)

* **Core Entities:**
  * `member`: `mid` (PK), `m_name`, `birthday`, `email`, `phone`, `location`, `confirm`, `public`, and composite/multivalued `info` (`account`, `password`).
  * `pet`: weak/keyed entity with `pid` (PK), `p_name`, `species`, `variety`, `gender`, `p_age`, `location`, `chip`, `vaccine`, `ligation`, `content`.
  * `follow-up`: `pid` (PK), `p_name`, `species`, `age`, `adopt_date`, `content`.
* **Subtypes / Roles:** Overlapping specialization of `member` into `adopter` and `publisher`.
* **Multivalued / Image Attributes:** `p_image` (`id`, `image_name`, `image_location`) and `f_image` (`id`, `image_name`, `image_location`).
* **Relationships:** `browse` (M:N with `freq`), `publish` (1:N), `adopt` (1:N), `provide` (1:N).

### Relational Schema Summary

![Relational Schema Diagram](images/schema_diagram.png)

* `info` (**mid**, *account*, password) $\rightarrow$ references `member(mid)`
* `member` (**mid**, email, phone, m_name, birthday, location, public, confirm)
* `pet` (**pid**, *mid*, vaccine, ligation, p_age, location, gender, chip, species, p_name, variety, content) $\rightarrow$ references `member(mid)`
* `adopter` (**mid**, **pid**) $\rightarrow$ references `member(mid)`, `pet(pid)`
* `publisher` (**mid**, **pid**) $\rightarrow$ references `member(mid)`, `pet(pid)`
* `follow-up` (**pid**, *mid*, content, age, p_name, species, adopt_date) $\rightarrow$ references `member(mid)`
* `browse` (**pid**, freq) $\rightarrow$ references `pet(pid)`
* `p_image` (**pid**, **id**, image_name, image_location) $\rightarrow$ references `pet(pid)`
* `f_image` (**pid**, **id**, image_name, image_location) $\rightarrow$ references `follow-up(pid)`

---

## 4. Database Data & Collection Sources

Our database is populated with manually curated records:
* **20 pet listings** collected manually from public shelter websites, personal sources, Facebook groups, and WePet (an existing rehoming platform).
* **5 adoption experience-sharing posts**.
* **10 user accounts**, consisting of **3 public shelter accounts** and **7 individual accounts**.

*(No automated web crawling was used; all records were gathered and entered manually.)*

---

## 5. Feature Specifications

* User Registration & Login
* **Password Encryption / Hashing**
* Member Profile & Record Editing (with format validation)
* Keyword Search (Pets & Experience Posts)
* Pet Listing & Experience Post Upload
* View Counter (Browse Frequency & Trending Pets)
* Post-Adoption Follow-Up & Experience Sharing
* Adoption Registration & Applicant Screening
* **Pet Recommendation System (Advanced Feature)**

---

## 6. Basic Functionalities & Security

* **Registration:** Users create an account with a username and password (with an optional flag for public shelter accounts).
* **Login:** Authenticates members to unlock full platform features. Guests without an account can only browse listings and use the recommendation questionnaire.
* **Password Encryption (Hashing):** To enhance web security and protect user credentials, all user passwords are encrypted into ~60-character hashed strings before being stored in the `info` table, rather than saved in plaintext.
* **Profile & Record Editing:** Members can update their encrypted password, personal profile (required before registering for adoption, with built-in format validation for phone numbers and email addresses), pet listings, and adoption experience posts.
* **Search:** Supports keyword queries across pet name, species, breed/variety, location, and publisher account.
* **Data Upload:** Members can publish new pet listings with photos; adopters and members can upload adoption stories.
* **View Counter:** Tracks visit frequency (`freq`) for each pet listing and highlights the top 2 most-viewed pets on the homepage.
* **Experience Sharing / Follow-Up:** Allows publishers to see post-adoption updates and photos, while enabling members to share adoption reflections.
* **Adoption Registration:** Lets publishers view a list of registered applicants and their profile details for initial screening.

---

## 7. SQL & PHP/PDO Code Snippets

### Account Authentication, Password Encryption, Registration & Profile Management
```php
// Login lookup
$stmt = $db->prepare("SELECT * FROM info WHERE account = :user");
$stmt->execute(['user' => $user]);
$db_info = $stmt->fetch(PDO::FETCH_ASSOC);

// Check duplicate account
$checkUserQuery = $db->prepare("SELECT * FROM info WHERE account = ?");
$checkUserQuery->execute([$user]);
$existingUser = $checkUserQuery->fetch(PDO::FETCH_ASSOC);

// Generate new member ID and register account with encrypted (hashed) password
$sql = "SELECT MAX(mid) FROM info";
$newmid = $db->query($sql)->fetchColumn() + 1;

$request = $db->prepare("INSERT INTO info (mid, account, password) VALUES (?, ?, ?)");
$request->execute([$newmid, $user, $hashedPassword]);

$request = $db->prepare("INSERT INTO member (mid) VALUES (?)");
$request->execute([$newmid]);

if ($_POST['public']) {
    $sql = "UPDATE member SET public = ? WHERE mid = ?";
    $db->prepare($sql)->execute([TRUE, $newmid]);
}

// Update member profile and set confirmation flag
$confirm = TRUE;
$sql = "UPDATE member SET m_name = ?, birthday = ?, email = ?, phone = ?, location = ?, confirm = ? WHERE mid = ?";
$db->prepare($sql)->execute([$name, $birthday, $email, $phone, $location, $confirm, $mid]);

// Update encrypted password
$sql = "UPDATE info SET password = ? WHERE mid = ?";
$db->prepare($sql)->execute([$hashedPassword, $mid]);
```

### Cascading Account & Record Deletion
```php
// Delete a member account along with all published pets, images, generated pages, and related records
$bows = $db->query("SELECT * FROM pet WHERE mid = '$mid'");
foreach ($bows as $bow) {
    $rows = $db->query("SELECT * FROM p_image WHERE pid = '$bow[pid]'");
    foreach ($rows as $row) {
        if (file_exists('pets/' . $row["image_location"])) {
            unlink('pets/' . $row["image_location"]);
        }
    }
    $db->exec("DELETE FROM pet WHERE pid = '$bow[pid]'");
    $db->exec("DELETE FROM p_image WHERE pid = '$bow[pid]'");
    $db->exec("DELETE FROM adopter WHERE pid = '$bow[pid]'");
    $db->exec("DELETE FROM browse WHERE pid = '$bow[pid]'");
    $db->exec("DELETE FROM publisher WHERE pid = '$bow[pid]'");

    $filename = 'pets/' . ((int)$bow['pid']) . '.php';
    unlink($filename);
}
$db->exec("DELETE FROM member WHERE mid = '$mid'");
$db->exec("DELETE FROM info WHERE mid = '$mid'");

// Delete a follow-up experience post and its image files
$rows = $db->query("SELECT * FROM f_image WHERE pid = '$id'");
foreach ($rows as $row) {
    if (file_exists($row["image_location"])) {
        unlink($row["image_location"]);
    }
}
$db->exec("DELETE FROM follow_up WHERE pid = '$id'");
$db->exec("DELETE FROM f_image WHERE pid = '$id'");
```

### Pet Listings: CRUD & Filtering
```php
// Filter listings by individual (public = 0) or public shelter (public = 1)
$rows = $db->query("SELECT * FROM pet p JOIN member m WHERE p.mid = m.mid AND m.public = 0;");
$rows = $db->query("SELECT * FROM pet p JOIN member m WHERE p.mid = m.mid AND m.public = 1;");

// Insert new pet + initialize browse counter + record publisher mapping
$sql = "INSERT INTO pet(mid, pid, p_name, gender, species, vaccine, ligation, p_age, content, chip, location, variety)
        VALUES($mid, $newpid, $newname, $newgender, $newspecies, $newvaccine, $newligation, $newage, $newcontent, $newchip, $newlocation, $newvariety)";
$db->exec($sql);
$db->exec("INSERT INTO browse (pid, freq) VALUES($newpid, 0)");
$db->exec("INSERT INTO publisher (mid, pid) VALUES($mid, $newpid)");

// Update pet details
$sql = "UPDATE pet SET p_name=?, species=?, gender=?, vaccine=?, content=?, p_age=?, variety=?, location=?, chip=?, ligation=? WHERE pid=?";
$db->prepare($sql)->execute([$newname, $newspecies, $newgender, $newvaccine, $newcontent, $newage, $newvariety, $newlocation, $newchip, $newligation, $id]);
```

### Experience Sharing (Follow-Up) & Image Management
```php
// Generate new IDs for follow-up post and image
$newpid = $db->query("SELECT MAX(pid) FROM follow_up")->fetchColumn() + 1;
$newid  = $db->query("SELECT MAX(id) FROM f_image")->fetchColumn() + 1;

// Check existing images to prevent filename overwrite
$exists = $db->query("SELECT * FROM f_image;");

// Insert follow-up image metadata
$db->setAttribute(PDO::ATTR_ERRMODE, PDO::ERRMODE_EXCEPTION);
$sql = "INSERT INTO f_image(id, pid, image_name, image_location) VALUES ('$newid', '$newpid', '$file_name', '$path')";
$db->exec($sql);

// Fetch cover photo (LIMIT 1) and update post content
$bow = $db->query("SELECT * FROM f_image f WHERE f.pid = '$row[pid]' LIMIT 1;")->fetch();

$sql = "UPDATE follow_up SET content=? WHERE pid=?";
$db->prepare($sql)->execute([$newcontent, $id]);
```

### Search & Trending Queries
```php
// Search pet listings by name, location, species, variety, or publisher account
$search = $_POST['keyword'];
$stmt = $db->prepare(
    "SELECT * FROM pet p
     JOIN publisher u ON p.pid = u.pid
     JOIN info i ON u.mid = i.mid
     WHERE p.p_name LIKE ? OR p.location LIKE ? OR p.species LIKE ? OR p.variety LIKE ? OR i.account LIKE ?"
);
$searchKeyword = "%$search%";
$stmt->execute([$searchKeyword, $searchKeyword, $searchKeyword, $searchKeyword, $searchKeyword]);
$rows = $stmt->fetchAll();

// Search follow-up posts (falls back to all posts if no keyword is submitted)
if (isset($_POST['keyword'])) {
    $stmt = $db->prepare(
        "SELECT * FROM follow_up f JOIN info i ON f.mid = i.mid
         WHERE f.p_name LIKE ? OR f.species LIKE ? OR i.account LIKE ?"
    );
    $searchKeyword = "%{$_POST['keyword']}%";
    $stmt->execute([$searchKeyword, $searchKeyword, $searchKeyword]);
    $rows = $stmt->fetchAll();
} else {
    $rows = $db->query("SELECT * FROM follow_up;");
}

// Top 2 most-viewed pets for homepage
$rows = $db->query("SELECT * FROM pet p JOIN browse b ON p.pid = b.pid ORDER BY b.freq DESC LIMIT 2;");
```

### View Counter & Adoption Registration
```php
// Increment view count and select listing background photo
$count = $db->query("SELECT freq FROM browse WHERE pid = '$newpid'")->fetchColumn() + 1;
$db->prepare("UPDATE browse SET freq=? WHERE pid=?")->execute([$count, $newpid]);
$bow = $db->query("SELECT * FROM p_image p WHERE p.pid = '$row[pid]' LIMIT 1 OFFSET 1;")->fetch();

// Register adoption interest
$pid = $_POST['pid'];
$db->exec("INSERT INTO adopter (mid, pid) VALUES($mid, $pid)");

// Retrieve adopter applicant list for a specific pet
$sql = "SELECT * FROM adopter a
        JOIN member m ON a.mid = m.mid
        JOIN info i ON a.mid = i.mid
        WHERE a.pid = " . $row['pid'];
$rows = $db->query($sql);

// Check if current member has already registered to adopt this pet
$pid = $db->query("SELECT pid FROM adopter WHERE mid = $mid")->fetchColumn();
if ($pid != NULL && $pid == $row['pid']) {
    echo "<p id='reserved'>已登記領養</p>";
}
```

---

## 8. Dataflow & User Journey

1. **Registration & Login:** Users enter a username, password, password confirmation, and an optional public shelter checkbox. The password is encrypted into a ~60-character hash and stored in `info`, while a corresponding profile record is created in `member`. Upon login, authenticated navigation features are unlocked.
2. **Homepage & Trending Listings:** Displays the top 2 most-viewed pets ranked by `browse.freq` (with hover details), a global search bar, and external links to animal welfare organizations (e.g., Help Save A Pet Fund Taiwan and Animal Rescue Team Taiwan).

![Homepage Popular Pets](images/homepage_popular_pets_hover.png)

3. **Member Profile & Account Management:** Members must complete their profile (name, birthday, email, phone, and location) before registering to adopt. From this page, users can edit their information, change their encrypted password, or trigger a cascading account deletion.

![Member Profile Edit](images/member_info_edit.png)

4. **Adoption Listings (Individual & Public Shelter):** Listings are separated into **Individual Rehoming** (`public = 0`) and **Public Shelter Adoption** (`public = 1`).
5. **Upload, Edit, & Delete Pets:** Members can upload pet photos and attributes to generate a dedicated listing page, edit details (such as species, location, microchip, neutering status, description, and vaccination records) inline, or delete the listing along with its images and generated PHP file.

![Pet Listing Edit](images/pet_info_edit.png)

6. **Experience Sharing (Follow-Up):** Users can browse shared adoption stories in a card gallery, click the `+` button to upload new experiences with photos and adoption dates, and view, edit, or delete individual posts.

![Experience Sharing Gallery](images/pets_adoption_page_hover.png)

![Adoption Experience Detail](images/pet_adopt_info.png)

7. **Pet Recommendation Questionnaire:** Users answer 7 multiple-choice questions covering temperament, size, activity level, allergies, expected lifespan, stranger friendliness, and trainability. The form submits to the Flask/TensorFlow backend and returns a tailored breed recommendation (e.g., German Shepherd).

![Pet Recommendation System](images/recommend_system.png)

---

## 9. Advanced Feature: Recommendation System

Our advanced feature is a **TensorFlow-based pet recommendation system** integrated with a 7-question multiple-choice web form. Because the 7 questions can produce $3 \times 3 \times 3 \times 2 \times 3 \times 2 \times 2 = 648$ distinct input combinations, we mapped model predictions to **10 target pet outcomes** to avoid combinatorial explosion and deliver a single, actionable recommendation. Implementing this feature required cross-language data transmission (PHP $\leftrightarrow$ Python), virtual environment management, and machine learning model training.

---

## 10. Technical Challenges & Lessons Learned

* **Architecture Planning & Responsive Layout:** Insufficient upfront specification led to cascading rewrites across the codebase. Additionally, using fixed `px` values in CSS caused layout breakage on lower-resolution screens. Listing all planned features and responsive breakpoints early significantly improves development efficiency.
* **Python–PHP Integration:** Passing inference results from Python back to PHP via simple AJAX/API calls proved more complex than anticipated. We resolved this by running a **Flask** service to serialize and exchange JSON payloads between Python and PHP (noting that persisting results directly to the database would introduce additional engineering overhead).
* **Environment Management:** Managing Python dependencies and module loading required substantial upfront effort; adopting **Anaconda** greatly simplified virtual environment setup.

---

## 11. Plan vs. Execution & Post-Mortem

Drafting the initial EER diagram and relational schema intuitively without sufficient upfront normalization caused logical conflicts during database creation, forcing iterative redesigns while coding. Several originally planned features—including form CAPTCHA verification, expanded public shelter profiles, and a real-time chat system—were cut due to time and technical constraints. For future projects, dividing tasks according to team members' strengths and enforcing stricter milestone schedules will lead to a more polished outcome.

---

## 12. Demo Video

* **Walkthrough:** [Shih-Chuan Tung MengWuHui Demo](https://drive.google.com/file/d/1PlyVm-kHe8xRpgzHhrYddblZbIfxJJaj/view?usp=sharing)
