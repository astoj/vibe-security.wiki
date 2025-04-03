<html><head></head><body><h1>API Security Best Practices</h1>
<p>APIs (Application Programming Interfaces) are the connective tissue of modern applications. Securing APIs is critical as they often expose sensitive data and functionality. This guide covers comprehensive API security best practices to protect your services.</p>
<h2>API Security Fundamentals</h2>
<h3>Types of API Vulnerabilities</h3>
<ol>
<li><strong>Authentication flaws</strong> - Weak or missing authentication mechanisms</li>
<li><strong>Authorization issues</strong> - Improper access controls</li>
<li><strong>Input validation gaps</strong> - Accepting and processing malicious input</li>
<li><strong>Excessive data exposure</strong> - Returning more data than necessary</li>
<li><strong>Resource constraints lacking</strong> - Allowing excessive usage or abuse</li>
<li><strong>Security misconfigurations</strong> - Insecure default settings</li>
<li><strong>Injection flaws</strong> - Command or query injection vulnerabilities</li>
<li><strong>Improper assets management</strong> - Unpatched or deprecated API versions</li>
</ol>
<h2>Authentication &amp; Authorization</h2>
<h3>API Authentication Methods</h3>

Method | Description | Best For
-- | -- | --
API Keys | Simple secret tokens | Low-risk internal APIs, developer access
Bearer Tokens | Tokens passed in headers | Most API scenarios, especially JWTs
OAuth 2.0 | Token delegation framework | Complex permissions, third-party integrations
mTLS | Mutual certificate authentication | High-security environments


<h3>Implementing JWT Authentication</h3>
<pre><code class="language-javascript">// Node.js/Express example with JWT
const express = require('express');
const jwt = require('jsonwebtoken');
const app = express();

// Middleware to authenticate JWT
function authenticateToken(req, res, next) {
  const authHeader = req.headers['authorization'];
  const token = authHeader &amp;&amp; authHeader.split(' ')[1];
  
  if (!token) return res.status(401).json({ error: 'Access token required' });
  
  jwt.verify(token, process.env.JWT_SECRET, (err, user) =&gt; {
    if (err) return res.status(403).json({ error: 'Invalid or expired token' });
    req.user = user;
    next();
  });
}

// Protected route
app.get('/api/protected-resource', authenticateToken, (req, res) =&gt; {
  res.json({ data: 'This is protected data', user: req.user });
});

// Token issuance (login)
app.post('/api/login', (req, res) =&gt; {
  // Verify credentials (simplified)
  const user = authenticateUser(req.body.username, req.body.password);
  
  if (!user) {
    return res.status(401).json({ error: 'Invalid credentials' });
  }
  
  // Create tokens
  const accessToken = jwt.sign(
    { id: user.id, username: user.username, role: user.role }, 
    process.env.JWT_SECRET, 
    { expiresIn: '15m' }
  );
  
  const refreshToken = jwt.sign(
    { id: user.id }, 
    process.env.REFRESH_TOKEN_SECRET, 
    { expiresIn: '7d' }
  );
  
  // Store refresh token securely (e.g., database)
  saveRefreshToken(user.id, refreshToken);
  
  res.json({ 
    accessToken, 
    refreshToken,
    expiresIn: 900 // 15 minutes in seconds
  });
});

// Token refresh endpoint
app.post('/api/refresh-token', (req, res) =&gt; {
  const refreshToken = req.body.refreshToken;
  
  if (!refreshToken) {
    return res.status(401).json({ error: 'Refresh token required' });
  }
  
  // Verify token is valid and in our database
  if (!isValidRefreshToken(refreshToken)) {
    return res.status(403).json({ error: 'Invalid refresh token' });
  }
  
  jwt.verify(refreshToken, process.env.REFRESH_TOKEN_SECRET, (err, user) =&gt; {
    if (err) return res.status(403).json({ error: 'Invalid token' });
    
    // Get full user data for new access token
    const userData = getUserData(user.id);
    
    const accessToken = jwt.sign(
      { id: userData.id, username: userData.username, role: userData.role },
      process.env.JWT_SECRET,
      { expiresIn: '15m' }
    );
    
    res.json({ 
      accessToken, 
      expiresIn: 900 // 15 minutes in seconds
    });
  });
});
</code></pre>
<h3>API Authorization with Role-Based Access Control</h3>
<pre><code class="language-javascript">// Middleware for role-based authorization
function checkRole(roles) {
  return (req, res, next) =&gt; {
    // Get user from JWT authentication middleware
    const user = req.user;
    
    if (!user) {
      return res.status(401).json({ error: 'Authentication required' });
    }
    
    if (!roles.includes(user.role)) {
      return res.status(403).json({ error: 'Insufficient permissions' });
    }
    
    next();
  };
}

// Apply role checks to routes
app.get('/api/users', 
  authenticateToken, 
  checkRole(['admin']), 
  (req, res) =&gt; {
    // Only admins can access this endpoint
    res.json({ users: getAllUsers() });
  }
);

app.get('/api/products', 
  authenticateToken, 
  checkRole(['admin', 'manager', 'viewer']),
  (req, res) =&gt; {
    // Multiple roles can access this endpoint
    res.json({ products: getProducts() });
  }
);
</code></pre>
<h3>Fine-Grained Permission Control</h3>
<pre><code class="language-javascript">// Permission-based authorization (more flexible than roles)
function checkPermission(permission) {
  return async (req, res, next) =&gt; {
    const user = req.user;
    
    if (!user) {
      return res.status(401).json({ error: 'Authentication required' });
    }
    
    // Get user permissions from database
    const userPermissions = await getUserPermissions(user.id);
    
    if (!userPermissions.includes(permission)) {
      return res.status(403).json({ error: 'Insufficient permissions' });
    }
    
    next();
  };
}

// Apply permission checks
app.post('/api/articles', 
  authenticateToken,
  checkPermission('articles:create'),
  (req, res) =&gt; {
    // Create article logic
  }
);

app.delete('/api/articles/:id', 
  authenticateToken,
  checkPermission('articles:delete'),
  (req, res) =&gt; {
    // Delete article logic
  }
);
</code></pre>
<h2>API Input Validation</h2>
<h3>Comprehensive Request Validation</h3>
<p>Using Express validator for Node.js:</p>
<pre><code class="language-javascript">const { body, param, query, validationResult } = require('express-validator');

app.post('/api/users',
  // Validate request body
  [
    body('username')
      .isLength({ min: 3, max: 50 }).withMessage('Username must be 3-50 characters')
      .isAlphanumeric().withMessage('Username must contain only letters and numbers'),
    
    body('email')
      .isEmail().withMessage('Must provide a valid email')
      .normalizeEmail(),
    
    body('role')
      .isIn(['admin', 'user', 'manager']).withMessage('Invalid role specified')
      .optional(),
    
    body('settings.*').optional() // Allow any settings object structure
  ],
  (req, res) =&gt; {
    // Check for validation errors
    const errors = validationResult(req);
    if (!errors.isEmpty()) {
      return res.status(400).json({ errors: errors.array() });
    }
    
    // Process valid input
    createUser(req.body);
    res.status(201).json({ message: 'User created successfully' });
  }
);

app.get('/api/products',
  // Validate query parameters
  [
    query('page')
      .optional()
      .isInt({ min: 1 }).withMessage('Page must be a positive integer')
      .toInt(),
    
    query('limit')
      .optional()
      .isInt({ min: 1, max: 100 }).withMessage('Limit must be between 1-100')
      .toInt(),
    
    query('sort')
      .optional()
      .isIn(['name', 'price', 'date']).withMessage('Invalid sort field')
  ],
  (req, res) =&gt; {
    const errors = validationResult(req);
    if (!errors.isEmpty()) {
      return res.status(400).json({ errors: errors.array() });
    }
    
    // Use validated and sanitized query params
    const { page = 1, limit = 20, sort = 'date' } = req.query;
    const products = getProducts(page, limit, sort);
    
    res.json({ products });
  }
);

app.get('/api/products/:id',
  // Validate URL parameters
  param('id').isInt().withMessage('Product ID must be an integer'),
  (req, res) =&gt; {
    const errors = validationResult(req);
    if (!errors.isEmpty()) {
      return res.status(400).json({ errors: errors.array() });
    }
    
    const product = getProductById(req.params.id);
    if (!product) {
      return res.status(404).json({ error: 'Product not found' });
    }
    
    res.json({ product });
  }
);
</code></pre>
<h3>API Data Filtering and Sanitization</h3>
<pre><code class="language-javascript">// Sanitize and filter sensitive data
app.get('/api/users/:id', authenticateToken, async (req, res) =&gt; {
  const user = await getUserById(req.params.id);
  
  if (!user) {
    return res.status(404).json({ error: 'User not found' });
  }
  
  // Filter out sensitive data based on requesting user's role
  const isAdmin = req.user.role === 'admin';
  const isSameUser = req.user.id === user.id;
  
  // Create sanitized response
  const sanitizedUser = {
    id: user.id,
    username: user.username,
    email: isSameUser || isAdmin ? user.email : undefined,
    role: isAdmin ? user.role : undefined,
    createdAt: user.createdAt,
    // Only include personal details if admin or same user
    ...(isSameUser || isAdmin ? {
      personalDetails: user.personalDetails
    } : {})
  };
  
  res.json({ user: sanitizedUser });
});
</code></pre>
<h2>Rate Limiting and Resource Protection</h2>
<h3>API Rate Limiting</h3>
<p>Using Express Rate Limit:</p>
<pre><code class="language-javascript">const rateLimit = require('express-rate-limit');

// Global rate limiter - applies to all endpoints
const globalLimiter = rateLimit({
  windowMs: 15 * 60 * 1000, // 15 minutes
  max: 100, // Limit each IP to 100 requests per windowMs
  standardHeaders: true, // Return rate limit info in the `RateLimit-*` headers
  legacyHeaders: false, // Disable the `X-RateLimit-*` headers
  message: {
    error: 'Too many requests, please try again later.'
  }
});

// Apply global rate limiting
app.use(globalLimiter);

// Create specific limiters for sensitive endpoints
const authLimiter = rateLimit({
  windowMs: 60 * 60 * 1000, // 1 hour
  max: 5, // 5 failed attempts per hour
  standardHeaders: true,
  skipSuccessfulRequests: true, // Only count failed requests
  message: {
    error: 'Too many failed login attempts, please try again later.'
  }
});

// Apply to login endpoint
app.post('/api/login', authLimiter, loginHandler);

// Create tier-based rate limits
const freeTierLimiter = rateLimit({
  windowMs: 60 * 60 * 1000, // 1 hour window
  max: 100, // 100 requests per hour
  keyGenerator: (req) =&gt; req.user.id, // Rate limit by user ID, not IP
  standardHeaders: true,
  message: {
    error: 'Rate limit exceeded for free tier.'
  }
});

const premiumTierLimiter = rateLimit({
  windowMs: 60 * 60 * 1000, // 1 hour window
  max: 1000, // 1000 requests per hour
  keyGenerator: (req) =&gt; req.user.id,
  standardHeaders: true,
  message: {
    error: 'Rate limit exceeded for premium tier.'
  }
});

// Dynamic rate limiting based on user tier
app.use('/api/data', authenticateToken, (req, res, next) =&gt; {
  if (req.user.tier === 'premium') {
    premiumTierLimiter(req, res, next);
  } else {
    freeTierLimiter(req, res, next);
  }
});
</code></pre>
<h3>Payload Size Limits</h3>
<pre><code class="language-javascript">// Limit JSON body size
app.use(express.json({ limit: '10kb' }));

// Limit URL-encoded data
app.use(express.urlencoded({ extended: true, limit: '10kb' }));

// Custom file upload limits per route
const multer = require('multer');
const upload = multer({
  limits: {
    fileSize: 5 * 1024 * 1024 // 5MB
  }
});

app.post('/api/upload/avatar', 
  authenticateToken, 
  upload.single('avatar'),
  (req, res) =&gt; {
    // Handle avatar upload
  }
);

app.post('/api/upload/document', 
  authenticateToken, 
  upload.single('document'),
  (req, res) =&gt; {
    // Handle document upload
  }
);
</code></pre>
<h2>Secure Response Handling</h2>
<h3>HTTP Security Headers</h3>
<pre><code class="language-javascript">const helmet = require('helmet');

// Apply security headers to all routes
app.use(helmet());

// Configure specific headers
app.use(helmet({
  contentSecurityPolicy: {
    directives: {
      defaultSrc: ["'self'"],
      scriptSrc: ["'self'", "trusted-scripts.com"],
      objectSrc: ["'none'"],
      upgradeInsecureRequests: []
    }
  },
  crossOriginResourcePolicy: { policy: "same-site" },
  crossOriginOpenerPolicy: { policy: "same-origin" }
}));

// Add custom security headers
app.use((req, res, next) =&gt; {
  res.setHeader('Permissions-Policy', 'camera=(), microphone=(), geolocation=()');
  next();
});
</code></pre>
<h3>CORS Configuration</h3>
<pre><code class="language-javascript">const cors = require('cors');

// Basic CORS setup
const corsOptions = {
  origin: 'https://yourapplication.com', // Restrict to your domain
  methods: ['GET', 'POST', 'PUT', 'DELETE'], // Allowed methods
  allowedHeaders: ['Content-Type', 'Authorization'], // Allowed headers
  exposedHeaders: ['Content-Range', 'X-Total-Count'], // Expose these headers
  credentials: true, // Allow cookies
  maxAge: 86400 // Cache preflight requests for 24 hours
};

app.use(cors(corsOptions));

// Dynamic CORS based on environment
if (process.env.NODE_ENV === 'development') {
  app.use(cors({
    origin: '*', // Allow any origin in development
    credentials: true
  }));
} else {
  app.use(cors({
    origin: [
      'https://production-app.com',
      'https://admin.production-app.com'
    ],
    credentials: true
  }));
}

// Route-specific CORS
app.options('/api/special-endpoint', cors({
  origin: 'https://partner-site.com',
  methods: ['POST'],
  allowedHeaders: ['Content-Type', 'Authorization', 'X-Special-Header']
}));

app.post('/api/special-endpoint', 
  cors({
    origin: 'https://partner-site.com',
    methods: ['POST'],
    allowedHeaders: ['Content-Type', 'Authorization', 'X-Special-Header']
  }),
  (req, res) =&gt; {
    // Handle special endpoint
  }
);
</code></pre>
<h2>API Logging and Monitoring</h2>
<h3>Secure API Logging</h3>
<pre><code class="language-javascript">const winston = require('winston');
const expressWinston = require('express-winston');

// Create sanitized transport
const logger = winston.createLogger({
  level: 'info',
  format: winston.format.combine(
    winston.format.timestamp(),
    winston.format.json()
  ),
  transports:
</code></pre>
</body></html>