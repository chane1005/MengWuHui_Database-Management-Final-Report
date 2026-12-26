# MengWuHui_Database-Management-Final-Report-Pet-Adoption-Rehoming-Platform
A PHP/MySQL pet adoption and rehoming web platform (Mengwuhui) featuring adopter pre-screening, adoption-experience sharing, view-count tracking, password hashing, and a Flask-served TensorFlow pet recommendation system.

## 1. Project Overview & Accomplishments

Our project is a pet and animal adoption and rehoming platform (**MengWuHui / 萌物匯**). Beyond basic adoption listings, we built an adoption experience-sharing section where users can share their firsthand adoption stories and insights. In addition, we designed and illustrated the website logo ourselves, and all photographs used in the UI were taken by our team.

---

## 2. Usefulness & Real-World Problems Solved

Existing adoption platforms (such as WePet) generally require prospective adopters to proactively contact rehomers, and logged-in users can often view rehomers' personal contact information directly—creating potential privacy and safety risks from bad actors. To address this, we redesigned the workflow so interested adopters register their intent, allowing rehomers to view key applicant details (such as location and birth date) and perform initial screening before sharing direct contact info.

Furthermore, our experience-sharing section helps prospective adopters prepare realistically and lowers hesitation toward adoption. Adding a recommendation system also helps users gain clearer insight into which type of animal best fits their lifestyle.

---

## 3. EER Diagram & Relational Schema

### Entities & Relationships (from EER Diagram)
* **Core Entities:** `member` (with composite/multivalued `info`: `account`, `password`; attributes: `mid`, `m_name`, `birthday`, `email`, `phone`, `location`, `confirm`, `public`), `pet` (weak/keyed entity with `pid`; attributes: `p_name`, `species`, `variety`, `gender`, `p_age`, `location`, `chip`, `vaccine`, `ligation`, `content`), `follow-up` (`pid`, `p_name`, `species`, `age`, `adopt_date`, `content`).
* **Subtypes / Roles:** Disjoint/overlapping specialization of `member` into `adopter` and `publisher`.
* **Multivalued / Image Attributes:** `p_image` (`id`, `image_name`, `image_location`), `f_image` (`id`, `image_name`, `image_location`).
* **Relationships:** `browse` (M:N with `freq`), `publish` (1:N), `adopt` (1:N), `provide` (1:N).

### Relational Schema Summary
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

Our database contains:
* **20 pet listings** collected manually from shelter websites, personal sources, Facebook groups, and WePet (another rehoming platform).
* **5 adoption experience-sharing posts**.
* **10 user accounts**, consisting of **3 public shelter accounts** and **7 individual accounts**.

*(No automated web crawling was used; all data was gathered manually.)*

---

## 5. Feature Specifications

* Registration
* Login
* Profile / Record Editing
* Search
* Data Upload
* View Counter (Browse Frequency)
* Following / Tracking
* Adoption Registration
* Password Hashing / Encryption
* Recommendation System (Advanced Feature)

---

## 6. Basic Functionalities

* **Registration:** Create an account and password to become a member.
* **Login:** Unlock authenticated features (guests can only browse and use the recommendation form).
* **Editing:** Update password, member profile (required for certain actions, with format validation for phone and email), pet listings, and adoption experiences.
* **Search:** Query by keyword across pet name, species, variety/breed, and publisher.
* **Upload:** Members can add pet listings; adopters/users can share adoption experiences.
* **View Counter:** Track how many times a pet listing is visited.
* **Experience / Follow-Up:** Enables publishers to see post-adoption photos/updates and allows members to share adoption stories.
* **Adoption Registration:** Lets publishers view registered applicants and their information for preliminary screening.
* **Password Encryption:** Hashes passwords into roughly 60-character strings to improve security.

---

## 7. SQL & PHP/PDO Code Snippets

### ID Generation & Duplicate File Checks
```php
$sql = "SELECT MAX(pid) FROM follow_up";
$res = $db->query($sql);
$newpid = $res->fetchColumn();
$newpid++;

$sql = "SELECT MAX(id) FROM f_image";
$res = $db->query($sql);
$newid = $res->fetchColumn();
$newid++;

$sql = "SELECT * FROM f_image;";
$exists = $db->query($sql);
```

### Deleting Follow-Up Records & Associated Files
```php
$sql = "SELECT * FROM f_image WHERE pid = '$id'";
$rows = $db->query($sql);
foreach ($rows as $row) {
    if (file_exists($row["image_location"])) {
        unlink($row["image_location"]);
    }
}
$sql = "DELETE FROM follow_up WHERE pid = '$id'";
$db->exec($sql);
$sql = "DELETE FROM f_image WHERE pid = '$id'";
$db->exec($sql);
```

### Search, Trending Pets, & Authentication Queries
```php
// Search follow-up posts
$stmt = $db->prepare(
    "SELECT * FROM follow_up f JOIN info i ON f.mid = i.mid
     WHERE f.p_name LIKE ? OR f.species LIKE ? OR i.account LIKE ?"
);
$searchKeyword = "%$search%";
$stmt->execute([$searchKeyword, $searchKeyword, $searchKeyword]);
$rows = $stmt->fetchAll();

// Top 2 most-viewed pets for homepage
$rows = $db->query(
    "SELECT * FROM pet p JOIN browse b ON p.pid = b.pid ORDER BY b.freq DESC LIMIT 2;"
);

// Login lookup
$stmt = $db->prepare("SELECT * FROM info WHERE account = :user");
$stmt->execute(['user' => $user]);
$db_info = $stmt->fetch(PDO::FETCH_ASSOC);
```

### Account Creation, Pet Insertion, & Adoption Registration
```php
// Check duplicate account
$checkUserQuery = $db->prepare("SELECT * FROM info WHERE account = ?");
$checkUserQuery->execute([$user]);
$existingUser = $checkUserQuery->fetch(PDO::FETCH_ASSOC);

// Insert new pet + browse counter + publisher mapping
$sql = "INSERT INTO pet(mid, pid, p_name, gender, species, vaccine, ligation, p_age, content, chip, location, variety)
        VALUES($mid, $newpid, $newname, $newgender, $newspecies, $newvaccine, $newligation, $newage, $newcontent, $newchip, $newlocation, $newvariety)";
$db->exec($sql);
$sql = "INSERT INTO browse (pid, freq) VALUES($newpid, 0)";
$db->exec($sql);
$sql = "INSERT INTO publisher (mid, pid) VALUES($mid, $newpid)";
$db->exec($sql);

// Register adoption interest
$sql = "INSERT INTO adopter (mid, pid) VALUES($mid, $pid)";
$db->exec($sql);
```

### View Count Increment & Adopter List
```php
$sql = "SELECT freq FROM browse WHERE pid = '$newpid'";
$res = $db->query($sql);
$count = $res->fetchColumn();
$count++;
$sql = "UPDATE browse SET freq=? WHERE pid=?";
$db->prepare($sql)->execute([$count, $newpid]);

$sql = "SELECT * FROM adopter a
        JOIN member m ON a.mid = m.mid
        JOIN info i ON a.mid = i.mid
        WHERE a.pid = " . $row['pid'];
$rows = $db->query($sql);
```

---

## 8. Dataflow & User Journey (Screenshots Overview)

1. **Registration:** User enters username, password, confirmation, and optional public shelter checkbox $\rightarrow$ creates account in `info`/`member`.
2. **Login:** Authenticates credentials and loads session navigation.
3. **Homepage & External Links:** Displays top 2 trending pets by `freq`, search bar, and external charity/shelter links.
4. **Member Profile & Account Management:** Requires profile completion (name, birthday, email, phone, location) before adopting; supports editing, password change, and cascading account deletion.
5. **Adoption Listings:** Split into **Individual Rehoming** and **Public Shelter Adoption**.
6. **Upload, Edit, & Delete Pets:** Users upload photos and pet attributes, edit descriptions/vaccines inline, or delete listings and generated PHP pages.
7. **Experience Sharing:** Users upload adoption stories with dates, species, and photos, and edit/delete entries.
8. **Recommendation Questionnaire:** 7 multiple-choice questions (temperament, size, activity level, allergies, lifespan, stranger friendliness, trainability) $\rightarrow$ outputs a recommended breed (e.g., German Shepherd).

---

## 9. Advanced Feature: Recommendation System

Our advanced feature is a **TensorFlow-based recommendation system** accessed via a multiple-choice web form. Because the 7 form questions can produce $3 \times 3 \times 3 \times 2 \times 3 \times 2 \times 2 = 648$ combinations, we mapped outputs to **10 target pet outcomes** to prevent combinatorial explosion and return a single clear recommendation. It qualifies as an advanced feature because it required cross-language data transfer, virtual environment setup, and model training.

---

## 10. Technical Challenges & Lessons Learned

* **Architecture & Responsive Layout:** Unclear upfront requirements led to cascading rewrites, and fixed `px` CSS rules caused layout breakage on lower-resolution screens. Listing all planned features early improves scheduling.
* **Python–PHP Integration:** Passing inference results from Python to PHP proved harder than expected via direct AJAX/API calls, so we set up a **Flask** service exchanging JSON between Python and PHP (with database persistence adding extra overhead).
* **Environment Management:** Dependency and module loading took significant upfront effort; using **Anaconda** made environment management much smoother.

---

## 11. Plan vs. Execution & Post-Mortem

Drafting the EER model and relational schema intuitively without enough upfront rigor caused logical issues during database implementation, forcing iterative redesigns. Several planned features—including form CAPTCHA, richer public shelter profiles, and a chat feature—were cut due to time and skill constraints. Future teams should divide tasks according to member strengths and manage time more strictly.
