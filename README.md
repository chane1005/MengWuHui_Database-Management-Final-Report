# MengWuHui - Database Management Final Report
### A Pet-Adoption-Rehoming-Platform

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

### Account Authentication, Registration & Profile Management
```php
// Login lookup
$stmt = $db->prepare("SELECT * FROM info WHERE account = :user");
$stmt->execute(['user' => $user]);
$db_info = $stmt->fetch(PDO::FETCH_ASSOC);

// Check duplicate account
$checkUserQuery = $db->prepare("SELECT * FROM info WHERE account = ?");
$checkUserQuery->execute([$user]);
$existingUser = $checkUserQuery->fetch(PDO::FETCH_ASSOC);

// Generate new member ID and register account (with optional shelter flag)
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

// Update password
$sql = "UPDATE info SET password = ? WHERE mid = ?";
$db->prepare($sql)->execute([$hashedPassword, $mid]);
```

### Cascading Account & Record Deletion
```php
// Delete a member account along with all published pets, images, and related records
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
