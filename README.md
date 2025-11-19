# BUILD-A-REST-API-WITH-FLASK-
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Flask REST API - User Management</title>
    <style>
        :root {
            --color-bg-primary: #1a1a1a;
            --color-bg-secondary: #2d2d2d;
            --color-text-primary: #ffffff;
            --color-text-secondary: #b0b0b0;
            --color-accent: #4CAF50;
            --color-accent-hover: #45a049;
            --color-error: #f44336;
            --color-success: #4CAF50;
            --color-warning: #ff9800;
            --color-border: #404040;
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', 'Roboto', sans-serif;
            background: var(--color-bg-primary);
            color: var(--color-text-primary);
            line-height: 1.6;
            padding: 20px;
        }

        .container {
            max-width: 1400px;
            margin: 0 auto;
        }

        header {
            text-align: center;
            margin-bottom: 40px;
            padding: 30px 20px;
            background: var(--color-bg-secondary);
            border-radius: 12px;
            border: 1px solid var(--color-border);
        }

        h1 {
            font-size: 2.5em;
            margin-bottom: 10px;
            background: linear-gradient(135deg, var(--color-accent), #81C784);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
        }

        .subtitle {
            color: var(--color-text-secondary);
            font-size: 1.1em;
        }

        .main-grid {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 30px;
            margin-bottom: 30px;
        }

        @media (max-width: 1024px) {
            .main-grid {
                grid-template-columns: 1fr;
            }
        }

        .card {
            background: var(--color-bg-secondary);
            border-radius: 12px;
            padding: 25px;
            border: 1px solid var(--color-border);
            box-shadow: 0 4px 6px rgba(0, 0, 0, 0.3);
        }

        .card h2 {
            margin-bottom: 20px;
            font-size: 1.5em;
            color: var(--color-accent);
            border-bottom: 2px solid var(--color-border);
            padding-bottom: 10px;
        }

        .form-group {
            margin-bottom: 20px;
        }

        label {
            display: block;
            margin-bottom: 8px;
            color: var(--color-text-secondary);
            font-weight: 500;
            font-size: 0.9em;
        }

        input[type="text"],
        input[type="email"],
        input[type="number"],
        select {
            width: 100%;
            padding: 12px 15px;
            background: var(--color-bg-primary);
            border: 1px solid var(--color-border);
            border-radius: 8px;
            color: var(--color-text-primary);
            font-size: 1em;
            transition: all 0.3s ease;
        }

        input:focus, select:focus {
            outline: none;
            border-color: var(--color-accent);
            box-shadow: 0 0 0 3px rgba(76, 175, 80, 0.1);
        }

        button {
            padding: 12px 24px;
            background: var(--color-accent);
            color: white;
            border: none;
            border-radius: 8px;
            font-size: 1em;
            font-weight: 600;
            cursor: pointer;
            transition: all 0.3s ease;
            width: 100%;
        }

        button:hover {
            background: var(--color-accent-hover);
            transform: translateY(-2px);
            box-shadow: 0 4px 12px rgba(76, 175, 80, 0.3);
        }

        button:active {
            transform: translateY(0);
        }

        .btn-secondary {
            background: #666;
            margin-top: 10px;
        }

        .btn-secondary:hover {
            background: #555;
        }

        .btn-group {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 10px;
        }

        .user-item {
            background: var(--color-bg-primary);
            padding: 15px;
            margin-bottom: 12px;
            border-radius: 8px;
            border: 1px solid var(--color-border);
            transition: all 0.3s ease;
        }

        .user-item:hover {
            border-color: var(--color-accent);
            transform: translateX(5px);
        }

        .user-info {
            margin-bottom: 10px;
        }

        .user-info strong {
            color: var(--color-accent);
            margin-right: 8px;
        }

        .user-actions {
            display: flex;
            gap: 10px;
            margin-top: 10px;
        }

        .user-actions button {
            flex: 1;
            padding: 8px 12px;
            font-size: 0.9em;
        }

        .btn-edit {
            background: #2196F3;
        }

        .btn-edit:hover {
            background: #1976D2;
        }

        .btn-delete {
            background: var(--color-error);
        }

        .btn-delete:hover {
            background: #d32f2f;
        }

        .notification {
            position: fixed;
            top: 20px;
            right: 20px;
            padding: 15px 25px;
            border-radius: 8px;
            color: white;
            font-weight: 600;
            box-shadow: 0 4px 12px rgba(0, 0, 0, 0.3);
            z-index: 1000;
            animation: slideIn 0.3s ease;
            max-width: 400px;
        }

        @keyframes slideIn {
            from {
                transform: translateX(400px);
                opacity: 0;
            }
            to {
                transform: translateX(0);
                opacity: 1;
            }
        }

        .notification.success {
            background: var(--color-success);
        }

        .notification.error {
            background: var(--color-error);
        }

        .notification.warning {
            background: var(--color-warning);
        }

        .empty-state {
            text-align: center;
            padding: 40px 20px;
            color: var(--color-text-secondary);
        }

        .empty-state svg {
            width: 80px;
            height: 80px;
            margin-bottom: 20px;
            opacity: 0.5;
        }

        .api-docs {
            background: var(--color-bg-secondary);
            border-radius: 12px;
            padding: 25px;
            border: 1px solid var(--color-border);
            margin-top: 30px;
        }

        .api-docs h2 {
            margin-bottom: 20px;
            color: var(--color-accent);
        }

        .endpoint {
            background: var(--color-bg-primary);
            padding: 15px;
            margin-bottom: 15px;
            border-radius: 8px;
            border-left: 4px solid var(--color-accent);
        }

        .endpoint-method {
            display: inline-block;
            padding: 4px 12px;
            border-radius: 4px;
            font-weight: 700;
            font-size: 0.85em;
            margin-right: 10px;
            color: white;
        }

        .method-get { background: #2196F3; }
        .method-post { background: #4CAF50; }
        .method-put { background: #FF9800; }
        .method-delete { background: #f44336; }

        .endpoint-path {
            font-family: monospace;
            color: var(--color-text-primary);
            font-size: 1.1em;
        }

        .endpoint-desc {
            color: var(--color-text-secondary);
            margin-top: 8px;
            font-size: 0.95em;
        }

        code {
            background: var(--color-bg-primary);
            padding: 2px 6px;
            border-radius: 4px;
            font-family: monospace;
            color: var(--color-accent);
        }

        pre {
            background: var(--color-bg-primary);
            padding: 15px;
            border-radius: 8px;
            overflow-x: auto;
            margin-top: 10px;
            border: 1px solid var(--color-border);
        }

        .stats {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(150px, 1fr));
            gap: 15px;
            margin-bottom: 20px;
        }

        .stat-card {
            background: var(--color-bg-primary);
            padding: 15px;
            border-radius: 8px;
            text-align: center;
            border: 1px solid var(--color-border);
        }

        .stat-value {
            font-size: 2em;
            font-weight: 700;
            color: var(--color-accent);
        }

        .stat-label {
            color: var(--color-text-secondary);
            font-size: 0.9em;
            margin-top: 5px;
        }
    </style>
</head>
<body>
    <div class="container">
        <header>
            <h1>Flask REST API - User Management System</h1>
            <p class="subtitle">Complete CRUD Operations with In-Memory Storage</p>
        </header>

        <div class="stats">
            <div class="stat-card">
                <div class="stat-value" id="totalUsers">0</div>
                <div class="stat-label">Total Users</div>
            </div>
            <div class="stat-card">
                <div class="stat-value" id="activeUsers">0</div>
                <div class="stat-label">Active Users</div>
            </div>
            <div class="stat-card">
                <div class="stat-value" id="apiCalls">0</div>
                <div class="stat-label">API Calls</div>
            </div>
        </div>

        <div class="main-grid">
            <!-- Create/Update User Form -->
            <div class="card">
                <h2 id="formTitle">Create New User</h2>
                <form id="userForm">
                    <input type="hidden" id="userId">
                    
                    <div class="form-group">
                        <label for="name">Full Name *</label>
                        <input type="text" id="name" required placeholder="Enter full name">
                    </div>

                    <div class="form-group">
                        <label for="email">Email Address *</label>
                        <input type="email" id="email" required placeholder="user@example.com">
                    </div>

                    <div class="form-group">
                        <label for="age">Age</label>
                        <input type="number" id="age" min="1" max="150" placeholder="Enter age">
                    </div>

                    <div class="form-group">
                        <label for="role">Role</label>
                        <select id="role">
                            <option value="user">User</option>
                            <option value="admin">Admin</option>
                            <option value="moderator">Moderator</option>
                            <option value="guest">Guest</option>
                        </select>
                    </div>

                    <div class="btn-group">
                        <button type="submit" id="submitBtn">Create User</button>
                        <button type="button" class="btn-secondary" id="cancelBtn" style="display: none;">Cancel Edit</button>
                    </div>
                </form>
            </div>

            <!-- User List -->
            <div class="card">
                <h2>Users List</h2>
                <div id="usersList"></div>
            </div>
        </div>

        <!-- API Documentation -->
        <div class="api-docs">
            <h2>📚 API Documentation</h2>
            
            <div class="endpoint">
                <span class="endpoint-method method-get">GET</span>
                <span class="endpoint-path">/api/users</span>
                <div class="endpoint-desc">Retrieve all users</div>
                <pre><code>curl http://localhost:5000/api/users</code></pre>
            </div>

            <div class="endpoint">
                <span class="endpoint-method method-get">GET</span>
                <span class="endpoint-path">/api/users/&lt;id&gt;</span>
                <div class="endpoint-desc">Retrieve a specific user by ID</div>
                <pre><code>curl http://localhost:5000/api/users/1</code></pre>
            </div>

            <div class="endpoint">
                <span class="endpoint-method method-post">POST</span>
                <span class="endpoint-path">/api/users</span>
                <div class="endpoint-desc">Create a new user</div>
                <pre><code>curl -X POST http://localhost:5000/api/users \
  -H "Content-Type: application/json" \
  -d '{"name": "John Doe", "email": "john@example.com", "age": 30, "role": "user"}'</code></pre>
            </div>

            <div class="endpoint">
                <span class="endpoint-method method-put">PUT</span>
                <span class="endpoint-path">/api/users/&lt;id&gt;</span>
                <div class="endpoint-desc">Update an existing user</div>
                <pre><code>curl -X PUT http://localhost:5000/api/users/1 \
  -H "Content-Type: application/json" \
  -d '{"name": "John Updated", "email": "john.updated@example.com"}'</code></pre>
            </div>

            <div class="endpoint">
                <span class="endpoint-method method-delete">DELETE</span>
                <span class="endpoint-path">/api/users/&lt;id&gt;</span>
                <div class="endpoint-desc">Delete a user by ID</div>
                <pre><code>curl -X DELETE http://localhost:5000/api/users/1</code></pre>
            </div>

            <h3 style="margin-top: 30px; margin-bottom: 15px; color: var(--color-text-primary);">Request/Response Format</h3>
            
            <div style="background: var(--color-bg-primary); padding: 15px; border-radius: 8px; margin-bottom: 15px;">
                <strong style="color: var(--color-accent);">User Object:</strong>
                <pre><code>{
  "id": 1,
  "name": "John Doe",
  "email": "john@example.com",
  "age": 30,
  "role": "user",
  "created_at": "2025-11-19T19:30:00",
  "active": true
}</code></pre>
            </div>

            <div style="background: var(--color-bg-primary); padding: 15px; border-radius: 8px;">
                <strong style="color: var(--color-accent);">Error Response:</strong>
                <pre><code>{
  "error": "Not Found",
  "message": "User with ID 999 not found",
  "status": 404
}</code></pre>
            </div>
        </div>
    </div>

    <script>
        // Simulated API - In-Memory User Storage
        class UserAPI {
            constructor() {
                this.users = [];
                this.nextId = 1;
                this.apiCallCount = 0;
                this.initializeSampleData();
            }

            initializeSampleData() {
                const sampleUsers = [
                    { name: 'Alice Johnson', email: 'alice@example.com', age: 28, role: 'admin' },
                    { name: 'Bob Smith', email: 'bob@example.com', age: 35, role: 'user' },
                    { name: 'Carol Williams', email: 'carol@example.com', age: 42, role: 'moderator' }
                ];
                
                sampleUsers.forEach(user => this.createUser(user));
            }

            incrementApiCalls() {
                this.apiCallCount++;
                updateStats();
            }

            // GET all users
            getUsers() {
                this.incrementApiCalls();
                return {
                    success: true,
                    data: this.users,
                    count: this.users.length
                };
            }

            // GET user by ID
            getUser(id) {
                this.incrementApiCalls();
                const user = this.users.find(u => u.id === parseInt(id));
                
                if (!user) {
                    return {
                        success: false,
                        error: 'Not Found',
                        message: `User with ID ${id} not found`,
                        status: 404
                    };
                }

                return {
                    success: true,
                    data: user
                };
            }

            // POST - Create user
            createUser(userData) {
                this.incrementApiCalls();

                // Validation
                if (!userData.name || !userData.email) {
                    return {
                        success: false,
                        error: 'Bad Request',
                        message: 'Name and email are required fields',
                        status: 400
                    };
                }

                // Check if email already exists
                if (this.users.some(u => u.email === userData.email)) {
                    return {
                        success: false,
                        error: 'Conflict',
                        message: 'User with this email already exists',
                        status: 409
                    };
                }

                const newUser = {
                    id: this.nextId++,
                    name: userData.name,
                    email: userData.email,
                    age: userData.age || null,
                    role: userData.role || 'user',
                    created_at: new Date().toISOString(),
                    active: true
                };

                this.users.push(newUser);

                return {
                    success: true,
                    data: newUser,
                    message: 'User created successfully',
                    status: 201
                };
            }

            // PUT - Update user
            updateUser(id, userData) {
                this.incrementApiCalls();
                const index = this.users.findIndex(u => u.id === parseInt(id));

                if (index === -1) {
                    return {
                        success: false,
                        error: 'Not Found',
                        message: `User with ID ${id} not found`,
                        status: 404
                    };
                }

                // Check if email is being changed to an existing email
                if (userData.email && userData.email !== this.users[index].email) {
                    if (this.users.some(u => u.email === userData.email)) {
                        return {
                            success: false,
                            error: 'Conflict',
                            message: 'Email already in use by another user',
                            status: 409
                        };
                    }
                }

                // Update user fields
                this.users[index] = {
                    ...this.users[index],
                    name: userData.name || this.users[index].name,
                    email: userData.email || this.users[index].email,
                    age: userData.age !== undefined ? userData.age : this.users[index].age,
                    role: userData.role || this.users[index].role,
                    updated_at: new Date().toISOString()
                };

                return {
                    success: true,
                    data: this.users[index],
                    message: 'User updated successfully'
                };
            }

            // DELETE user
            deleteUser(id) {
                this.incrementApiCalls();
                const index = this.users.findIndex(u => u.id === parseInt(id));

                if (index === -1) {
                    return {
                        success: false,
                        error: 'Not Found',
                        message: `User with ID ${id} not found`,
                        status: 404
                    };
                }

                const deletedUser = this.users.splice(index, 1)[0];

                return {
                    success: true,
                    data: deletedUser,
                    message: 'User deleted successfully'
                };
            }
        }

        // Initialize API
        const api = new UserAPI();

        // UI Elements
        const userForm = document.getElementById('userForm');
        const usersList = document.getElementById('usersList');
        const formTitle = document.getElementById('formTitle');
        const submitBtn = document.getElementById('submitBtn');
        const cancelBtn = document.getElementById('cancelBtn');
        const userIdInput = document.getElementById('userId');

        // Form inputs
        const nameInput = document.getElementById('name');
        const emailInput = document.getElementById('email');
        const ageInput = document.getElementById('age');
        const roleInput = document.getElementById('role');

        // Load users on page load
        loadUsers();

        // Form submission
        userForm.addEventListener('submit', async (e) => {
            e.preventDefault();

            const userData = {
                name: nameInput.value.trim(),
                email: emailInput.value.trim(),
                age: ageInput.value ? parseInt(ageInput.value) : null,
                role: roleInput.value
            };

            let result;
            const userId = userIdInput.value;

            if (userId) {
                // Update existing user
                result = api.updateUser(userId, userData);
            } else {
                // Create new user
                result = api.createUser(userData);
            }

            if (result.success) {
                showNotification(result.message, 'success');
                resetForm();
                loadUsers();
            } else {
                showNotification(result.message, 'error');
            }
        });

        // Cancel edit
        cancelBtn.addEventListener('click', () => {
            resetForm();
        });

        // Load and display users
        function loadUsers() {
            const result = api.getUsers();
            
            if (result.success && result.data.length > 0) {
                usersList.innerHTML = result.data.map(user => `
                    <div class="user-item">
                        <div class="user-info">
                            <strong>ID:</strong> ${user.id}
                        </div>
                        <div class="user-info">
                            <strong>Name:</strong> ${user.name}
                        </div>
                        <div class="user-info">
                            <strong>Email:</strong> ${user.email}
                        </div>
                        ${user.age ? `<div class="user-info"><strong>Age:</strong> ${user.age}</div>` : ''}
                        <div class="user-info">
                            <strong>Role:</strong> ${user.role}
                        </div>
                        <div class="user-info" style="font-size: 0.85em; color: var(--color-text-secondary);">
                            <strong>Created:</strong> ${new Date(user.created_at).toLocaleString()}
                        </div>
                        <div class="user-actions">
                            <button class="btn-edit" onclick="editUser(${user.id})">Edit</button>
                            <button class="btn-delete" onclick="deleteUser(${user.id})">Delete</button>
                        </div>
                    </div>
                `).join('');
            } else {
                usersList.innerHTML = `
                    <div class="empty-state">
                        <svg fill="currentColor" viewBox="0 0 20 20">
                            <path d="M10 9a3 3 0 100-6 3 3 0 000 6zm-7 9a7 7 0 1114 0H3z"/>
                        </svg>
                        <p>No users found. Create your first user!</p>
                    </div>
                `;
            }

            updateStats();
        }

        // Edit user
        function editUser(id) {
            const result = api.getUser(id);

            if (result.success) {
                const user = result.data;
                userIdInput.value = user.id;
                nameInput.value = user.name;
                emailInput.value = user.email;
                ageInput.value = user.age || '';
                roleInput.value = user.role;

                formTitle.textContent = 'Update User';
                submitBtn.textContent = 'Update User';
                cancelBtn.style.display = 'block';

                // Scroll to form
                document.querySelector('.card').scrollIntoView({ behavior: 'smooth' });
            } else {
                showNotification(result.message, 'error');
            }
        }

        // Delete user
        function deleteUser(id) {
            if (confirm('Are you sure you want to delete this user?')) {
                const result = api.deleteUser(id);

                if (result.success) {
                    showNotification(result.message, 'success');
                    loadUsers();
                } else {
                    showNotification(result.message, 'error');
                }
            }
        }

        // Reset form
        function resetForm() {
            userForm.reset();
            userIdInput.value = '';
            formTitle.textContent = 'Create New User';
            submitBtn.textContent = 'Create User';
            cancelBtn.style.display = 'none';
        }

        // Update statistics
        function updateStats() {
            const result = api.getUsers();
            const activeUsers = result.data.filter(u => u.active).length;

            document.getElementById('totalUsers').textContent = result.count;
            document.getElementById('activeUsers').textContent = activeUsers;
            document.getElementById('apiCalls').textContent = api.apiCallCount;
        }

        // Show notification
        function showNotification(message, type = 'success') {
            const notification = document.createElement('div');
            notification.className = `notification ${type}`;
            notification.textContent = message;
            document.body.appendChild(notification);

            setTimeout(() => {
                notification.remove();
            }, 3000);
        }

        // Make functions globally accessible
        window.editUser = editUser;
        window.deleteUser = deleteUser;
    </script>
</body>
</html>
