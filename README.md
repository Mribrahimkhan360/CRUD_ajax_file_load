# CRUD_ajax_file_load
# CRUD with Image Upload - Complete Guide

## Step 1: Update Migration
Edit `database/migrations/xxxx_xx_xx_create_posts_table.php`:

```php
<?php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

return new class extends Migration
{
    public function up(): void
    {
        Schema::create('posts', function (Blueprint $table) {
            $table->id();
            $table->string('title');
            $table->text('content');
            $table->string('image')->nullable();
            $table->timestamps();
        });
    }

    public function down(): void
    {
        Schema::dropIfExists('posts');
    }
};
```

## Step 2: Update Model
Edit `app/Models/Post.php`:

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;

class Post extends Model
{
    protected $fillable = ['title', 'content', 'image'];
    protected $table = 'posts';

    public function getImageUrlAttribute()
    {
        return $this->image ? asset('storage/' . $this->image) : null;
    }
}
```

## Step 3: Create Storage Link
```bash
php artisan storage:link
```

## Step 4: Update Controller
Edit `app/Http/Controllers/PostController.php`:

```php
<?php

namespace App\Http\Controllers;

use App\Models\Post;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Storage;

class PostController extends Controller
{
    public function index()
    {
        return view('posts.index');
    }

    public function list()
    {
        $posts = Post::orderBy('id', 'desc')->get();
        
        // Add image URLs to each post
        $posts = $posts->map(function($post) {
            $post->image_url = $post->image ? asset('storage/' . $post->image) : null;
            return $post;
        });
        
        return response()->json($posts);
    }

    public function store(Request $request)
    {
        $validated = $request->validate([
            'title' => 'required|string|max:255',
            'content' => 'required|string|min:5',
            'image' => 'nullable|image|mimes:jpeg,png,jpg,gif,webp|max:2048',
        ]);

        $imagePath = null;
        if ($request->hasFile('image')) {
            $imagePath = $request->file('image')->store('posts', 'public');
            $validated['image'] = $imagePath;
        }

        $post = Post::create($validated);
        $post->image_url = $post->image ? asset('storage/' . $post->image) : null;

        return response()->json([
            'success' => true,
            'message' => 'Post created successfully',
            'data' => $post
        ], 201);
    }

    public function show($id)
    {
        $post = Post::find($id);

        if (!$post) {
            return response()->json(['message' => 'Post not found'], 404);
        }

        $post->image_url = $post->image ? asset('storage/' . $post->image) : null;
        return response()->json($post);
    }

    public function update(Request $request, $id)
    {
        $post = Post::find($id);

        if (!$post) {
            return response()->json(['message' => 'Post not found'], 404);
        }

        $validated = $request->validate([
            'title' => 'required|string|max:255',
            'content' => 'required|string|min:5',
            'image' => 'nullable|image|mimes:jpeg,png,jpg,gif,webp|max:2048',
        ]);

        // Handle image upload/replacement
        if ($request->hasFile('image')) {
            // Delete old image if it exists
            if ($post->image) {
                Storage::disk('public')->delete($post->image);
            }
            $imagePath = $request->file('image')->store('posts', 'public');
            $validated['image'] = $imagePath;
        }

        $post->update($validated);
        $post->image_url = $post->image ? asset('storage/' . $post->image) : null;

        return response()->json([
            'success' => true,
            'message' => 'Post updated successfully',
            'data' => $post
        ]);
    }

    public function destroy($id)
    {
        $post = Post::find($id);

        if (!$post) {
            return response()->json(['message' => 'Post not found'], 404);
        }

        // Delete image if it exists
        if ($post->image) {
            Storage::disk('public')->delete($post->image);
        }

        $post->delete();

        return response()->json([
            'success' => true,
            'message' => 'Post deleted successfully'
        ]);
    }
}
```

## Step 5: Update Routes (routes/web.php)
Routes remain the same as before.

## Step 6: Update Blade View
Replace `resources/views/posts/index.blade.php` with this updated version:

```blade
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Post Management</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            min-height: 100vh;
            padding: 20px;
        }

        .container {
            max-width: 900px;
            margin: 0 auto;
        }

        h1 {
            color: white;
            margin-bottom: 30px;
            text-align: center;
            font-size: 32px;
        }

        .form-section {
            background: white;
            padding: 30px;
            border-radius: 10px;
            box-shadow: 0 10px 30px rgba(0, 0, 0, 0.3);
            margin-bottom: 30px;
        }

        .form-group {
            margin-bottom: 20px;
        }

        label {
            display: block;
            margin-bottom: 8px;
            color: #333;
            font-weight: 600;
            font-size: 14px;
        }

        input[type="text"],
        input[type="file"],
        textarea {
            width: 100%;
            padding: 12px;
            border: 2px solid #e0e0e0;
            border-radius: 5px;
            font-size: 14px;
            font-family: Arial, sans-serif;
            transition: border-color 0.3s;
        }

        input[type="text"]:focus,
        input[type="file"]:focus,
        textarea:focus {
            outline: none;
            border-color: #667eea;
            box-shadow: 0 0 0 3px rgba(102, 126, 234, 0.1);
        }

        textarea {
            resize: vertical;
            min-height: 120px;
        }

        .file-input-wrapper {
            position: relative;
            overflow: hidden;
            display: inline-block;
            width: 100%;
        }

        input[type="file"] {
            position: absolute;
            left: -9999px;
        }

        .file-label {
            display: inline-block;
            padding: 12px;
            background: #f8f9fa;
            border: 2px dashed #667eea;
            border-radius: 5px;
            cursor: pointer;
            width: 100%;
            text-align: center;
            color: #667eea;
            font-weight: 600;
            transition: all 0.3s;
        }

        .file-label:hover {
            background: #e9ecef;
            border-color: #5568d3;
        }

        .file-name {
            margin-top: 8px;
            color: #666;
            font-size: 13px;
        }

        .image-preview {
            margin-top: 10px;
            max-width: 200px;
            border-radius: 5px;
            box-shadow: 0 2px 10px rgba(0, 0, 0, 0.1);
        }

        .button-group {
            display: flex;
            gap: 10px;
        }

        button {
            padding: 12px 25px;
            border: none;
            border-radius: 5px;
            cursor: pointer;
            font-size: 14px;
            font-weight: 600;
            transition: all 0.3s;
        }

        .btn-submit {
            background: #667eea;
            color: white;
            flex: 1;
        }

        .btn-submit:hover {
            background: #5568d3;
            transform: translateY(-2px);
            box-shadow: 0 5px 15px rgba(102, 126, 234, 0.4);
        }

        .btn-cancel {
            background: #6c757d;
            color: white;
            display: none;
            flex: 0.5;
        }

        .btn-cancel:hover {
            background: #5a6268;
        }

        .alert {
            padding: 15px;
            border-radius: 5px;
            margin-bottom: 20px;
            animation: slideDown 0.3s ease-out;
        }

        @keyframes slideDown {
            from {
                opacity: 0;
                transform: translateY(-20px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        .alert-success {
            background: #d4edda;
            color: #155724;
            border: 1px solid #c3e6cb;
        }

        .alert-error {
            background: #f8d7da;
            color: #721c24;
            border: 1px solid #f5c6cb;
        }

        .posts-section {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
            gap: 20px;
        }

        .post-card {
            background: white;
            padding: 0;
            border-radius: 10px;
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.1);
            transition: transform 0.3s, box-shadow 0.3s;
            overflow: hidden;
        }

        .post-card:hover {
            transform: translateY(-5px);
            box-shadow: 0 15px 30px rgba(0, 0, 0, 0.2);
        }

        .post-image {
            width: 100%;
            height: 200px;
            object-fit: cover;
            background: #f0f0f0;
        }

        .post-card-content {
            padding: 20px;
        }

        .post-card h3 {
            color: #333;
            margin-bottom: 10px;
            font-size: 18px;
            word-break: break-word;
        }

        .post-card p {
            color: #666;
            font-size: 13px;
            line-height: 1.6;
            margin-bottom: 15px;
            word-break: break-word;
            height: 60px;
            overflow: hidden;
        }

        .post-actions {
            display: flex;
            gap: 10px;
        }

        .btn-edit,
        .btn-delete {
            flex: 1;
            padding: 8px 12px;
            font-size: 12px;
            border: none;
            border-radius: 5px;
            cursor: pointer;
            transition: all 0.3s;
        }

        .btn-edit {
            background: #28a745;
            color: white;
        }

        .btn-edit:hover {
            background: #218838;
            transform: translateY(-2px);
        }

        .btn-delete {
            background: #dc3545;
            color: white;
        }

        .btn-delete:hover {
            background: #c82333;
            transform: translateY(-2px);
        }

        .no-posts {
            text-align: center;
            color: white;
            padding: 60px 20px;
            font-size: 18px;
        }

        .loading {
            text-align: center;
            color: white;
            padding: 40px;
            font-size: 16px;
        }

        .no-image {
            width: 100%;
            height: 200px;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            display: flex;
            align-items: center;
            justify-content: center;
            color: white;
            font-size: 12px;
        }
    </style>
</head>
<body>
    <div class="container">
        <h1>📝 Post Management System</h1>

        <div id="message"></div>

        <!-- Form Section -->
        <div class="form-section">
            <form id="postForm" enctype="multipart/form-data">
                @csrf
                <input type="hidden" id="postId" value="">

                <div class="form-group">
                    <label for="title">Post Title</label>
                    <input type="text" id="title" placeholder="Enter post title" required>
                </div>

                <div class="form-group">
                    <label for="content">Post Content</label>
                    <textarea id="content" placeholder="Enter post content" required></textarea>
                </div>

                <div class="form-group">
                    <label for="image">Post Image</label>
                    <div class="file-input-wrapper">
                        <input type="file" id="image" accept="image/jpeg,image/png,image/jpg,image/gif,image/webp">
                        <label for="image" class="file-label">📷 Click to upload image (Max 2MB)</label>
                    </div>
                    <div class="file-name" id="fileName"></div>
                    <img id="preview" class="image-preview" style="display: none;">
                </div>

                <div class="button-group">
                    <button type="submit" class="btn-submit" id="submitBtn">Add Post</button>
                    <button type="button" class="btn-cancel" id="cancelBtn">Cancel</button>
                </div>
            </form>
        </div>

        <!-- Posts Display Section -->
        <div class="posts-section" id="postsList">
            <div class="loading">Loading posts...</div>
        </div>
    </div>

    <script>
        const API_URL = '/api/posts';
        const csrfToken = document.querySelector('input[name="_token"]').value;

        // Handle file input
        document.getElementById('image').addEventListener('change', function(e) {
            const file = e.target.files[0];
            const fileName = document.getElementById('fileName');
            const preview = document.getElementById('preview');

            if (file) {
                fileName.textContent = 'Selected: ' + file.name;
                const reader = new FileReader();
                reader.onload = function(event) {
                    preview.src = event.target.result;
                    preview.style.display = 'block';
                };
                reader.readAsDataURL(file);
            } else {
                fileName.textContent = '';
                preview.style.display = 'none';
            }
        });

        // Load all posts
        function loadPosts() {
            fetch(API_URL)
                .then(response => response.json())
                .then(posts => displayPosts(posts))
                .catch(error => showMessage('Error loading posts', 'error'));
        }

        // Display posts on page
        function displayPosts(posts) {
            const postsList = document.getElementById('postsList');
            
            if (posts.length === 0) {
                postsList.innerHTML = '<div class="no-posts">No posts yet. Create one to get started!</div>';
                return;
            }

            postsList.innerHTML = posts.map(post => `
                <div class="post-card">
                    ${post.image_url ? 
                        `<img src="${post.image_url}" alt="${escapeHtml(post.title)}" class="post-image">` :
                        `<div class="no-image">No Image</div>`
                    }
                    <div class="post-card-content">
                        <h3>${escapeHtml(post.title)}</h3>
                        <p>${escapeHtml(post.content)}</p>
                        <div class="post-actions">
                            <button class="btn-edit" onclick="editPost(${post.id})">Edit</button>
                            <button class="btn-delete" onclick="deletePost(${post.id})">Delete</button>
                        </div>
                    </div>
                </div>
            `).join('');
        }

        // Submit form (Create or Update)
        document.getElementById('postForm').addEventListener('submit', function(e) {
            e.preventDefault();
            
            const postId = document.getElementById('postId').value;
            const title = document.getElementById('title').value.trim();
            const content = document.getElementById('content').value.trim();
            const imageInput = document.getElementById('image');

            if (!title || !content) {
                showMessage('Please fill all fields', 'error');
                return;
            }

            const formData = new FormData();
            formData.append('title', title);
            formData.append('content', content);
            formData.append('_token', csrfToken);

            if (imageInput.files.length > 0) {
                formData.append('image', imageInput.files[0]);
            }

            const method = postId ? 'POST' : 'POST';
            const url = postId ? `${API_URL}/${postId}?_method=PUT` : API_URL;

            fetch(url, {
                method: method,
                headers: {
                    'X-CSRF-TOKEN': csrfToken
                },
                body: formData
            })
            .then(response => response.json())
            .then(data => {
                if (data.success) {
                    showMessage(data.message, 'success');
                    resetForm();
                    loadPosts();
                } else {
                    showMessage(data.message, 'error');
                }
            })
            .catch(error => {
                console.error('Error:', error);
                showMessage('Error saving post', 'error');
            });
        });

        // Edit post
        function editPost(id) {
            fetch(`${API_URL}/${id}`)
                .then(response => response.json())
                .then(post => {
                    document.getElementById('postId').value = post.id;
                    document.getElementById('title').value = post.title;
                    document.getElementById('content').value = post.content;
                    
                    if (post.image_url) {
                        const preview = document.getElementById('preview');
                        preview.src = post.image_url;
                        preview.style.display = 'block';
                        document.getElementById('fileName').textContent = 'Current image loaded';
                    }
                    
                    document.getElementById('submitBtn').textContent = 'Update Post';
                    document.getElementById('cancelBtn').style.display = 'block';
                    document.querySelector('.form-section').scrollIntoView({ behavior: 'smooth' });
                })
                .catch(error => showMessage('Error loading post', 'error'));
        }

        // Delete post
        function deletePost(id) {
            if (confirm('Are you sure you want to delete this post?')) {
                fetch(`${API_URL}/${id}`, {
                    method: 'DELETE',
                    headers: {
                        'X-CSRF-TOKEN': csrfToken
                    }
                })
                .then(response => response.json())
                .then(data => {
                    if (data.success) {
                        showMessage(data.message, 'success');
                        loadPosts();
                    }
                })
                .catch(error => showMessage('Error deleting post', 'error'));
            }
        }

        // Reset form
        function resetForm() {
            document.getElementById('postForm').reset();
            document.getElementById('postId').value = '';
            document.getElementById('submitBtn').textContent = 'Add Post';
            document.getElementById('cancelBtn').style.display = 'none';
            document.getElementById('fileName').textContent = '';
            document.getElementById('preview').style.display = 'none';
        }

        // Cancel editing
        document.getElementById('cancelBtn').addEventListener('click', resetForm);

        // Show message alert
        function showMessage(message, type) {
            const messageDiv = document.getElementById('message');
            messageDiv.innerHTML = `<div class="alert alert-${type}">${message}</div>`;
            setTimeout(() => messageDiv.innerHTML = '', 4000);
        }

        // Escape HTML to prevent XSS
        function escapeHtml(text) {
            const div = document.createElement('div');
            div.textContent = text;
            return div.innerHTML;
        }

        // Load posts when page loads
        loadPosts();
    </script>
</body>
</html>
```

## Key Changes for Image Upload

✅ Added `image` column to migration (nullable)<br />
✅ Updated model fillable array to include `image`<br />
✅ Added image upload validation in controller<br />
✅ Implemented storage link for public image access<br />
✅ Delete old image when updating/deleting posts<br />
✅ Image preview in form<br />
✅ Display images on post cards<br />
✅ FormData used for file upload<br />
✅ Max file size: 2MB<br />
✅ Supported formats: JPEG, PNG, GIF, WebP <br />

## Run Application
```bash
php artisan migrate
php artisan serve
```

Visit `http://localhost:8000`
