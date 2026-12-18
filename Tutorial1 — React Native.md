Page **1** of **12**

# TUTORIAL1 BY AZOBOU FOR 2026-2027

# TUTORAL CROSSPLATEFORME

# MATERIALS CIURCE

**Technology Stack:** React Native (TypeScript), Node.js, Express.js, MariaDB and React Native Testing Library **Total Marks: 20**

**Duration:** To be determined by the lecturer **General Instructions **

Read the case study carefully before answering the questions. 1. Answer all 20 questions.

2. For each question, select the correct option (A, B or C).

3. Complete the missing part of the SQL statement, TypeScript code or JavaScript code using your  selected answer. 4. For every question, briefly explain:

| o | What: What operation or correction is required? |
|:--- |:--- |
| o | Why: Why is this operation necessary? |
| o | How: How does the selected solution work? | o **Why:** Why is this operation necessary?

o **How:** How does the selected solution work?

5. Each question carries one (1) mark. Marks will be awarded for the correct answer and the  quality of the explanation, according to the lecturer's marking scheme.

# CASE STUDY CONTEXT

Students connected to a shared campus network use **CampusMarket**, a mobile marketplace application that allows them to buy, sell and discover academic items such as textbooks, scientific calculators and study notes.

The application is developed using React Native with TypeScript for the frontend, Node.js and Express.js for the backend, and MariaDB for database management. The application has two user roles:

- **• Buyer:** Can browse, search and save favourite listings.

- **• Seller:** Can create, update and delete their own listings.

The database, named campus\_market\_db, contains two main tables:

- • users: Stores user accounts, including unique email addresses, bcryptjs-hashed passwords and  user roles restricted to buyer or seller. The default role is buyer. Page **2** of **12**

# TUTORIAL1 BY AZOBOU FOR 2026-2027

- • items: Stores marketplace listings. Each listing belongs to a user through user\_id, which  references users(id). Deleting a user automatically deletes their listings. Prices are stored using DECIMAL(10, 2), while created\_at is automatically populated with the current timestamp. On the React Native frontend:

- • Shared TypeScript types define UserRole as 'buyer' \| 'seller'.

- • MarketContext manages listings and favourites.

- • ListingCard prevents a favourite-button press from triggering the card's navigation action.

- • HomeScreen uses useMemo to filter listings according to search text, category and maximum  price.

- • Navigation to ListingDetails passes the selected listing ID.

- • CreateListingScreen uses useEffect to load an existing listing for editing and preserves its  original ID when updating it. On the Node.js/Express backend:

- • itemModel.js uses parameterized SQL queries with? placeholders.

- • authMiddleware.js extracts JWT tokens from Bearer authorization headers.

- • authRoutes.js verifies submitted passwords against stored bcrypt hashes.

- • itemRoutes.js protects listing creation using authentication, seller authorization and imageupload middleware.

- • The backend checks listing ownership before allowing deletion.

- • server.js serves uploaded images from the local uploads directory.

Finally, automated tests are used to verify frontend behaviour and backend security. React Native Testing Library checks whether filtered items are absent from the interface, while HTTP tests verify that buyers cannot create marketplace listings.

# PART A: DATABASE MANAGEMENT (6 MARKS) **Database:** campus\_market\_db

**Instructions:** Select the correct SQL option to complete each statement. Then explain what the SQL instruction does, why it is required and how it works.

**Q1. Foreign Key and Referential Integrity (1 mark) **

The items table contains a user\_id column referencing the id column in users. You want all listings belonging to a user to be automatically removed when that user account is deleted. Complete the foreign key constraint:

FOREIGN KEY (user\_id) REFERENCES users(id) \[ BLANK A1 \]; Select the correct answer: Page **3** of **12**

# TUTORIAL1 BY AZOBOU FOR 2026-2027

# • • A. ON DELETE CASCADE

# • • B. ON DELETE NO ACTION

# • • C. ON DELETE SET NULL **Explanation:** - • What does the selected constraint do? - • Why is it appropriate for CampusMarket?

- • How does it affect the related records when a user is deleted? **Q2. Restricting User Roles (1 mark) **

The users table must allow only two roles: buyer and seller. A newly registered account should automatically receive the buyer role unless another valid role is explicitly assigned. Complete the column definition: role \[ BLANK A2 \] DEFAULT 'buyer', Select the correct answer: - • A. ENUM('buyer', 'seller')

# • • B. VARCHAR(10) UNIQUE - • C. SET('admin', 'guest')

**Explanation:** State what the selected data type does, why it is appropriate and how the default value is applied. **Q3. Storing Monetary Values (1 mark) **

CampusMarket must store listing prices accurately, including decimal values. Complete the column definition:

# price \[ BLANK A3 \] NOT NULL, Select the correct answer:

# • • A. DECIMAL(10, 2)

# • • B. FLOAT(2, 10)

# • • C. VARCHAR(20)

**Explanation:** State what the selected data type represents, why it is appropriate for monetary values and how its precision and scale work.

**Q4. Preventing Duplicate Email Addresses (1 mark) **

Each CampusMarket account must have a unique email address. Page **4** of **12**

# TUTORIAL1 BY AZOBOU FOR 2026-2027 Complete the column definition:

# email VARCHAR(150) \[ BLANK A4 \] NOT NULL, Select the correct answer:

# • • A. UNIQUE

# • • B. PRIMARY KEY

# • • C. AUTO\_INCREMENT

**Explanation:** Explain what the selected constraint does, why it is necessary and how it prevents duplicate email addresses.

**Q5. Automatic Creation Timestamp (1 mark) **

Whenever a new listing is inserted into items, MariaDB must automatically record its creation date and time. Complete the column definition: created\_at TIMESTAMP \[ BLANK A5 \], Select the correct answer:

# • • A. DEFAULT CURRENT\_TIMESTAMP

# • • B. ON UPDATE NULL

# • • C. DEFAULT '0000-00-00'

**Explanation:** Explain what the selected clause does, why it is useful and how MariaDB applies it when inserting a record.

**Q6. Dropping Tables with Foreign Key Dependencies (1 mark) **

You are restructuring the CampusMarket database and need to delete the users and items tables.

Since items references users through a foreign key, the dependent table must be dropped first. Complete the SQL statement:

# \[ BLANK A6 \];

# DROP TABLE IF EXISTS users; Select the correct answer:

# • • A. DROP TABLE IF EXISTS items

# • • B. ALTER TABLE users DROP COLUMN id - • C. TRUNCATE DATABASE campus\_market\_db Page **5** of **12**

# TUTORIAL1 BY AZOBOU FOR 2026-2027

**Explanation:** Explain what the selected SQL command does, why the order matters and how it resolves the foreign key dependency.

# PART B: FRONTEND DEVELOPMENT (6 MARKS)

**Technology:** React Native, TypeScript and Expo

**Instructions:** Complete each code fragment by selecting the correct option. Explain the purpose of the selected code and how it contributes to the CampusMarket application.

**Q7. Preserving Listing Identity During Updates (1 mark) **

In CreateListingScreen.tsx, a seller edits an existing listing. The application must preserve the original listing ID instead of generating a new one. Complete the update operation: if (editingId) \{ updateListing(\[ BLANK B7 \]); \} Select the correct answer: - • A. \{...newListing, id: editingId \}

- • B. \{...newListing, id: Date.now().toString() \} - • C. editingId

**Q8. Preventing Unintended Navigation (1 mark) **

In ListingCard.tsx, users can tap a favourite button inside a listing card. Tapping this button must not also trigger navigation to the listing details screen. Complete the event handler: onPress={event => {

# \[ BLANK B8 \]; onFavourite(); \}\} Select the correct answer: - • A. event.stopPropagation() - • B. event.preventDefault() - • C. navigation.goBack()

**Explanation:** Explain what the selected method does, why it is needed and how it prevents the card's press handler from being triggered. Page **6** of **12**

# TUTORIAL1 BY AZOBOU FOR 2026-2027

**Q9. Optimizing Listing Filtering with useMemo (1 mark) **

In HomeScreen.tsx, useMemo is used to avoid recalculating filtered listings unless one of the relevant values changes. Complete the dependency array: const filteredListings = useMemo(() =\> \{

return listings.filter(/\* filtering conditions \*/);

# \}, \[ BLANK B9 \]); Select the correct answer: - • A. listings, search, category, maxPrice - • B. No dependencies (\[\]) - • C. mockListings, role

**Explanation:** Explain what the dependency array does, why these four values are required and when React recalculates the filtered results.

**Q10. Defining Valid User Roles with TypeScript (1 mark) **

The application supports only two user roles. Define a TypeScript union type that restricts the role to these two values. Complete the declaration: export type UserRole = \[ BLANK B10 \]; Select the correct answer: - • A. 'buyer' \| 'seller' - • B. 'buyer' & 'seller' - • C. string\[\]

**Explanation:** Explain what a union type represents, why it is useful and how it prevents invalid role values during type checking.

**Q11. Passing Parameters During Navigation (1 mark) **

When a user selects a listing on HomeScreen.tsx, the application must open ListingDetails and pass the selected listing's ID. Complete the navigation statement: navigation.navigate('ListingDetails', \{

# \[ BLANK B11 \] \}); Select the correct answer: - • A. listingId: item.id Page **7** of **12**

# TUTORIAL1 BY AZOBOU FOR 2026-2027 - • B. item - • C. id: item.title

**Explanation:** Explain what navigation parameters do, why the listing ID is required and how the details screen uses it to retrieve the correct listing.

**Q12. Loading Existing Listing Data with useEffect (1 mark) **

When a seller opens an existing listing for editing, CreateListingScreen.tsx must load its current title and price into the form. Complete the dependency array: $$ useEffect(() => { $$ if (editingListing) \{ setTitle(editingListing.title); setPrice(String(editingListing.price)); \}

# \}, \[ BLANK B12 \]); Select the correct answer: - • A. editingListing - • B. handleSubmit - • C. Alert

**Explanation:** Explain what the selected dependency represents, why the effect must respond to changes in the listing being edited and how React uses the dependency array.

# PART C: BACKEND DEVELOPMENT AND SECURITY (6 MARKS)

**Technology:** Node.js, Express.js and MariaDB (mysql2)

**Instructions:** Complete each backend code fragment using the correct option. Explain the purpose of the selected code and its contribution to application security or functionality.

**Q13. Protecting the Listing Creation Route (1 mark) **

Only authenticated users with the seller role should be allowed to create listings. The route must also support uploading a single image.

Complete the middleware chain in routes/itemRoutes.js: router.post('/', \[

# \[ BLANK C13 \] ], async (req, res, next) => { // Listing creation logic Page **8** of **12**

# TUTORIAL1 BY AZOBOU FOR 2026-2027 \}); Select the correct answer:

- • A. verifyToken, authorizeRoles('seller'), upload.single('image')

- • B. authorizeRoles('seller'), verifyToken, upload.array('image')

- • C. upload.single('image'), authorizeRoles('buyer')

**Explanation:** Explain what each middleware does, why the order matters and how the route restricts listing creation to authorized sellers.

**Q14. Enforcing Listing Ownership (1 mark) **

A seller must only be allowed to delete listings that belong to their own account. If another seller attempts to delete the listing, the backend must return 403 Forbidden. Complete the ownership condition:

# if (\[ BLANK C14 \]) \{ return res.status(403).json(\{ success: false,

message: 'Forbidden: You can only delete your own listings.' \}); \} Select the correct answer: - • A. item.user\_id!== req.user.id - • B. item.id!== req.user.id - • C. req.user.role === 'seller'

**Explanation:** Explain what the selected condition checks, why ownership verification is necessary and how the server identifies the listing owner.

**Q15. Extracting a JWT from the Authorization Header (1 mark) **

The frontend sends a JWT using the following HTTP header: Authorization: Bearer eyJhbGciOiJIUzI1NiIs...

In authMiddleware.js, extract the token from the header. Complete the statement: const token = \[ BLANK C15 \]; Select the correct answer: - • A. authHeader.split(' ')\[1\] Page **9** of **12**

# TUTORIAL1 BY AZOBOU FOR 2026-2027 - • B. authHeader.replace('Token ', '') - • C. req.body.token

**Explanation:** Explain what the selected expression does, why the Bearer format is used and how the token is separated from the authorization scheme.

**Q16. Verifying a Submitted Password (1 mark) **

During login, the backend retrieves the user's account from MariaDB. The stored password is a bcrypt hash, not the original password.

Complete the password verification statement in authRoutes.js: const isMatch = await \[ BLANK C16 \]; Select the correct answer:

- • A. bcrypt.compare(password, user.password) - • B. password === user.password - • C. bcrypt.hash(password, user.password)

**Explanation:** Explain what the selected method does, why direct password comparison is inappropriate and how bcrypt verifies a submitted password against a stored hash.

**Q17. Preventing SQL Injection with Parameterized Queries (1 mark) **

In itemModel.js, the getById function retrieves a listing using its ID. Use a parameterized SQL query rather than inserting the ID directly into the SQL statement. Complete the query: const \[rows\] = await db.execute(

# 'SELECT \* FROM items WHERE id = \[ BLANK C17 \]', \[id\] ); Select the correct answer:

# • • A.? - • B. ${id} - • C.:id\_param

**Explanation:** Explain what the placeholder does, why parameterized queries improve security and how the id value is passed to MariaDB. **Q18. Serving Uploaded Images (1 mark) ** Page **10** of **12**

# TUTORIAL1 BY AZOBOU FOR 2026-2027

CampusMarket stores uploaded listing images in a local directory named uploads. The images must be accessible through URLs beginning with /uploads.

Complete the middleware configuration in server.js: app.use('/uploads', \[ BLANK C18 \]); Select the correct answer:

- • A. express.static(path.join(\_\_dirname, 'uploads')) - • B. express.json(\{ limit: 'uploads' \}) - • C. cors(\{ origin: 'uploads/' \})

**Explanation:** Explain what the selected middleware does, why it is needed and how it makes uploaded images accessible through HTTP URLs.

# PART D: APPLICATION TESTING (2 MARKS)

**Technology:** React Native Testing Library and HTTP testing

**Instructions:** Select the correct expected result or testing method. Explain what the test verifies and why the expected result is correct.

**Q19. Testing Filtered Listings in React Native (1 mark) **

In HomeScreen.test.tsx, a test searches for listings containing the keyword Java. The listing named Scientific Calculator should no longer appear in the rendered interface. Complete the assertion: expect(

# \[ BLANK D19 \] ).toBeNull(); Select the correct answer:

- • A. screen.queryByText('Scientific Calculator')

- • B. screen.getByText('Scientific Calculator')

- • C. screen.getByRole('alert', \{ name: 'Scientific Calculator' \})

**Explanation:** Explain what the selected query does, why it is appropriate for checking that an element is absent and what toBeNull() confirms.

**Q20. Testing Role-Based Authorization Through HTTP (1 mark) **

A user is successfully authenticated but has the buyer role. The user sends a POST request to create a new listing.

The backend route requires the seller role. Therefore, the request must be rejected. Page **11** of **12**

# TUTORIAL1 BY AZOBOU FOR 2026-2027 Complete the expected HTTP response:

### SECURITY TEST: Buyer Attempts to Create an Item

### Expected: \[ BLANK D20 \] Select the correct answer: - • A. 403 Forbidden - • B. 401 Unauthorized - • C. 201 Created

**Explanation:** Explain what the selected HTTP status code means, why it is appropriate for an authenticated buyer and how the backend authorization middleware enforces this restriction. Page **12** of **12**

# TUTORIAL1 BY AZOBOU FOR 2026-2027