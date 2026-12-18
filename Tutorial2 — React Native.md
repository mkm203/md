Page **1** of **10**

# TUTORIAL2 BY AZOBOU FOR 2026-2027

# TUTORAL CROSSPLATEFORME

# MATERIALS COURSE

# CASE STUDY 2: CAMPUSMARKET APPLICATION

**Technology Stack:** React Native (TypeScript), Expo, Node.js, Express.js, MariaDB, mysql2 and Jest **Total Marks: 20** **General Instructions **

Read the scenario carefully and answer all questions. For each question: 1. Select the correct answer (A, B or C).

2. Complete the missing part of the SQL statement, TypeScript code or JavaScript code. 3. Explain:

| o | What: What does the selected instruction or code do? |
|:--- |:--- |
| o | Why: Why is it necessary in CampusMarket? |
| o | How: How does it work in the application? |

o **Why:** Why is it necessary in CampusMarket?

o **How:** How does it work in the application? Each question carries one (1) mark.

# CASE STUDY CONTEXT

After developing the first version of CampusMarket, the development team decides to improve the application by connecting the React Native frontend to the Node.js/Express backend and MariaDB database.

The application must now support complete marketplace operations.

Buyers should be able to browse available listings, view product details, search for items and save their favourites. Sellers should be able to create, edit and delete their own listings. The team introduces several improvements:

- • The MariaDB database stores users and marketplace listings.

- • The backend exposes REST API endpoints for creating, retrieving, updating and deleting listings.

- • The frontend communicates with the backend using HTTP requests.

- • Forms validate user input before submitting data.

- • The backend validates incoming data before interacting with the database.

- • Passwords are hashed during account registration.

- • Uploaded images are checked for acceptable file types and sizes. Page **2** of **10**

# TUTORIAL2 BY AZOBOU FOR 2026-2027

- • Environment variables are used to protect sensitive configuration information.

- • The frontend displays loading indicators and error messages during API communication.

- • Automated tests verify successful operations, invalid requests and application behaviour.

Answer the following questions based on this improved version of CampusMarket.

# PART A: DATABASE DESIGN AND OPERATIONS (5 MARKS)

**Q1. Creating an Index for Faster Listing Searches (1 mark) **

CampusMarket contains thousands of listings. Users frequently search for products by category.

The development team decides to create an index on the category column of the items table to improve query performance. Complete the SQL statement:

# CREATE INDEX \[ BLANK A1 \] ON items(category); Select the correct answer: - • A. idx\_items\_category - • B. DROP items\_category - • C. PRIMARY items\_category

**Explanation:** State what an index does, why it is useful when searching listings and how it improves database query performance.

**Q2. Retrieving Listings with Seller Information (1 mark) **

The HomeScreen must display each listing together with the name of the seller who created it.

The listing information is stored in items, while seller information is stored in users. Complete the SQL query: SELECT items.title, items.price, users.email FROM items \[ BLANK A2 \] users ON items.user\_id = users.id; Select the correct answer:

# • • A. INNER JOIN

# • • B. DROP TABLE

# • • C. UPDATE

**Explanation:** State what the selected SQL operation does, why it is required and how it combines information from the two tables. Page **3** of **10**

# TUTORIAL2 BY AZOBOU FOR 2026-2027

**Q3. Retrieving Available Listings (1 mark) **

When a buyer opens CampusMarket, the application should display listings that are currently available.

Assume the items table contains a Boolean column named is\_available. Complete the SQL query: SELECT \* FROM items

# WHERE \[ BLANK A3 \] = TRUE; Select the correct answer: - • A. is\_available - • B. user\_id - • C. created\_at

**Explanation:** State what the condition does, why it is useful and how it filters the returned records. **Q4. Updating a Listing Price (1 mark) **

A seller changes the price of an existing textbook listing. The backend must update the corresponding database record using its ID. Complete the SQL statement: UPDATE items SET price =?

# WHERE \[ BLANK A4 \] =?; Select the correct answer: - • A. id - • B. title - • C. created\_at

**Explanation:** Explain what the UPDATE statement does, why the WHERE condition is necessary and how the two placeholders receive their values.

**Q5. Using a Database Transaction (1 mark) **

When a seller creates a listing, the application must insert the listing record and create an associated record in a separate listing\_images table.

Both operations must succeed together. If either operation fails, the database must cancel the changes.

Which SQL command should be used to permanently confirm both successful operations? Select the correct answer:

# • • A. COMMIT

# • • B. ROLLBACK Page **4** of **10**

# TUTORIAL2 BY AZOBOU FOR 2026-2027

# • • C. DROP

**Explanation:** Explain what the selected command does, why transactions are useful and how COMMIT works with ROLLBACK.

# PART B: FRONTEND DEVELOPMENT WITH REACT NATIVE AND TYPESCRIPT (5 MARKS)

**Q6. Managing Form Input with useState (1 mark) **

In CreateListingScreen.tsx, the seller enters the listing title. The application must store the entered value in component state. Complete the declaration:

const \[title, setTitle\] = useState(\[ BLANK B6 \]); Select the correct answer:

# • • A. '' - • B. null - • C. Alert.alert()

**Explanation:** Explain what useState does, why it is necessary for the title field and how the state setter updates the component.

**Q7. Displaying Listings Efficiently with FlatList (1 mark) **

The HomeScreen displays many marketplace listings. The development team uses FlatList to render the listing collection efficiently. Complete the component: \<FlatList data=\{listings\}

renderItem={({ item }) => <ListingCard listing={item} />}

# \[ BLANK B7 \] /> Select the correct answer: - • A. keyExtractor=\{(item) =\> item.id\} $$ - • B. onDelete={() => {}} $$ - • C. database=\{listings\}

**Explanation:** Explain what keyExtractor does, why each listing needs a unique key and how React Native uses these keys when rendering the list.

**Q8. Defining a Listing Interface (1 mark) **

The development team wants to ensure that all listing objects have the correct structure. Complete the TypeScript interface: Page **5** of **10**

# TUTORIAL2 BY AZOBOU FOR 2026-2027 interface Listing \{ id: string; title: string; price: number;

# \[ BLANK B8 \] \} Select the correct answer: - • A. category: string; - • B. category: number\[\]; - • C. category: boolean;

**Explanation:** Explain what an interface does, why it is useful for defining listing objects and how TypeScript checks that objects follow the declared structure.

**Q9. Displaying a Loading Indicator (1 mark) **

When the frontend requests listings from the backend, the response may take some time.

The application must display an activity indicator while the data is being retrieved. Complete the conditional rendering statement: \{loading? ( \<ActivityIndicator size="large" /\> ): ( \<ListingList listings=\{listings\} /\> )\}

Which condition should be used to stop displaying the loading indicator after the request finishes? Select the correct answer: - • A. setLoading(false) - • B. setLoading(true) - • C. setListings(\[\])

**Explanation:** Explain what the selected instruction does, why loading state is important and how it changes what the user sees.

**Q10. Making an HTTP Request from React Native (1 mark) **

The HomeScreen must retrieve marketplace listings from the backend API. Complete the request: const response = await fetch( Page **6** of **10**

# TUTORIAL2 BY AZOBOU FOR 2026-2027 '<http://localhost:5000/api/items',> \{ method: \[ BLANK B10 \] \} ); Select the correct answer:

# • • A. 'GET'

# • • B. 'DELETE'

# • • C. 'PATCH'

**Explanation:** Explain what the selected HTTP method does, why it is appropriate for retrieving listings and how the frontend receives the response.

# PART C: BACKEND DEVELOPMENT AND API INTEGRATION (6 MARKS)

**Q11. Hashing Passwords During Registration (1 mark) **

During registration, the backend must never store a user's original password directly in the database.

Complete the password hashing operation in authRoutes.js:

const hashedPassword = await bcrypt.\[ BLANK C11 \](password, 10); Select the correct answer: - • A. hash - • B. compare - • C. verifyToken

**Explanation:** Explain what the selected method does, why passwords must be hashed before storage and what the value 10 represents in bcrypt. **Q12. Validating Required Fields (1 mark) **

A seller submits a request to create a listing. The backend must reject the request if the title or price is missing. Complete the validation condition: if (!req.body.title \|\| \[ BLANK C12 \]) \{ return res.status(400).json(\{ message: 'Title and price are required.' \}); \} Select the correct answer: Page **7** of **10**

# TUTORIAL2 BY AZOBOU FOR 2026-2027 - • A.!req.body.price - • B. req.user.id - • C. req.params.id

**Explanation:** Explain what the condition checks, why server-side validation is necessary and how it prevents incomplete listing records.

**Q13. Returning the Correct HTTP Status After Creation (1 mark) **

A seller successfully creates a new listing. The backend must return an HTTP response indicating that a resource has been created. Complete the response: return res.status(\[ BLANK C13 \]).json(\{ success: true, message: 'Listing created successfully.', item: newItem \}); Select the correct answer:

# • • A. 201

# • • B. 404

# • • C. 500

**Explanation:** Explain what the selected HTTP status means, why it is appropriate and how the frontend can use the response.

**Q14. Using Environment Variables (1 mark) **

The backend database configuration contains sensitive information, including the database password.

The team decides to store these values in an environment file rather than writing them directly into application source code. Complete the database configuration:

const dbPassword = process.env.\[ BLANK C14 \]; Select the correct answer:

# • • A. DB\_PASSWORD - • B. password.js

# • • C. DATABASE\_FILE

**Explanation:** Explain what process.env does, why environment variables are useful and how they help protect sensitive configuration information. Page **8** of **10**

# TUTORIAL2 BY AZOBOU FOR 2026-2027

**Q15. Restricting Uploaded Image Types (1 mark) **

CampusMarket allows sellers to upload listing images. The backend must reject files that are not images.

In the Multer configuration, the fileFilter function checks the uploaded file's MIME type. Complete the condition:

if (file.mimetype.startsWith(\[ BLANK C15 \])) \{ callback(null, true); \} else \{

callback(new Error('Only image files are allowed.')); \} Select the correct answer: - • A. 'image/' - • B. 'application/' - • C. 'text/'

**Explanation:** Explain what MIME types represent, why uploaded files must be validated and how the selected condition accepts image files.

**Q16. Handling Errors in an Express Controller (1 mark) **

A database query fails while retrieving listings. The Express controller must pass the error to the application's error-handling middleware. Complete the error-handling instruction: try \{ const items = await itemModel.getAll(); res.json(items); \} catch (error) \{

# \[ BLANK C16 \]; \} Select the correct answer: - • A. next(error) - • B. res.sendStatus(201) - • C. console.log(items)

**Explanation:** Explain what the selected instruction does, why centralized error handling is useful and how Express receives the error. Page **9** of **10**

# TUTORIAL2 BY AZOBOU FOR 2026-2027

# PART D: TESTING AND APPLICATION QUALITY (4 MARKS)

**Q17. Testing a Successful API Request (1 mark) **

The development team writes an integration test to verify that the backend successfully retrieves listings.

The API returns an HTTP response containing the listing collection.

Which status code should the test expect when the request succeeds? Select the correct answer:

# • • A. 200 OK - • B. 403 Forbidden - • C. 500 Internal Server Error

**Explanation:** Explain what the selected status code means, why it is expected and how it helps verify the API response.

**Q18. Testing Invalid Listing Data (1 mark) **

A test sends a POST request to /api/items without providing a listing title.

The backend validation should reject the request before inserting anything into the database.

Which HTTP status code should the test expect? Select the correct answer: - • A. 400 Bad Request - • B. 201 Created - • C. 204 No Content

**Explanation:** Explain what the selected status code means, why the request is invalid and how the test verifies backend validation.

**Q19. Testing Database Operations Independently (1 mark) **

The development team wants to run automated tests without modifying the actual CampusMarket database used by the application. Which approach is most appropriate? Select the correct answer: - • A. Use a separate test database.

- • B. Run all tests directly on the production database.

- • C. Disable all database constraints during testing.

**Explanation:** Explain what a test database is, why it is important and how it protects the application's actual data during testing. Page **10** of **10**

# TUTORIAL2 BY AZOBOU FOR 2026-2027

**Q20. Testing the Complete Listing Creation Process (1 mark) **

The development team wants to verify the complete process of creating a listing:

1. The seller submits a listing form from React Native.

2. The frontend sends a POST request to Express. 3. Express validates the request.

4. The backend inserts the listing into MariaDB. 5. The API returns a successful response.

6. The frontend displays the newly created listing.

Which type of test is most appropriate for verifying this interaction across multiple application components? Select the correct answer: - • A. Integration test - • B. Unit test of a single function - • C. CSS styling test

**Explanation:** Explain what an integration test does, why it is appropriate for this scenario and how it verifies communication between different application components.