Welcome to the pos-paskaaa wiki!
# create.blade.php
<h3>Add Product</h3>
<form action="{{ route('products.store') }}" method="POST" enctype="multipart/form-data">
    {{ csrf_field() }}

    <label>Name</label>
    <input type="text" name="name">
    </br>
    <label>Description</label>
    <textarea name="description"></textarea>
    </br>
    <label>Price</label>
    <input type="number" name="price">
    </br>
    <label>Stock</label>
    <input type="number" name="stock">
    </br>
    <label>Category</label>
    <select name="categorie_id">
        <option value="">-- Choose Category --</option>
        @foreach ($categories as $category)
            <option value="{{ $category->categorie_id }}">
                {{ $category->name }}
            </option>
        @endforeach
    </select>
    </br>
    <label>Status</label>
    <select name="status">
        <option value="available" selected>Available</option>
        <option value="unavailable">Unavailable
        </option>
    </select>
    </br>
    <label>Image</label>
    <input type="file" name="image">
    </br>

    <button type="submit">Save</button>
</form>

# index.blade.php
<h3>Product</h3>
<table border="1">
    <thead>
        <tr>
            <th>no</th>
            <th>product name</th>
            <th>category</th>
            <th>price</th>
            <th>stock</th>
            <th>status</th>
            <th>image</th>
            <th>
                <a href="{{ route('products.create')}}">+ Create Category</a>
            </th>
        </tr>
    </thead>
    <tbody>
        @foreach ($products as $v )
        <tr>
            <td>{{$loop->iteration}}</td>
            <td>{{$v->name}}</td>
            <th>{{$v->categories->name?? '-'}}</th>
            <td>{{number_format($v->price, 0,',', '.')}}</td>
            <td>{{$v->stock}}</td>
            <td>{{ucfirst($v->status)}}</td>
            <td>
                @if ($v->image)
                <img src="{{ asset('storage/'.$v->image) }} width="100">
                @else
                -
                @endif
            </td>   
            <td>

                <form action="" method="POST" style="display: inline">
                {{ csrf_field() }}
                @method('DELETE')
                <a href="">Edit</a>
                <button type="submit" onclick="return confirm('are you sure to delete?')">
                    Delete
                    </button>
                </form>
            </td>
        </tr>
        @endforeach
    </tbody>
</table>

# welcome.blade.php
<!DOCTYPE html>
<html lang="{{ str_replace('_', '-', app()->getLocale()) }}">
    <head>
        <meta charset="utf-8">
        <meta name="viewport" content="width=device-width, initial-scale=1">

        <title>Laravel</title>

        <!-- Fonts -->
        <link href="https://fonts.googleapis.com/css?family=Nunito:200,600" rel="stylesheet">

        <!-- Styles -->
        <style>
            html, body {
                background-color: #fff;
                color: #636b6f;
                font-family: 'Nunito', sans-serif;
                font-weight: 200;
                height: 100vh;
                margin: 0;
            }

            .full-height {
                height: 100vh;
            }

            .flex-center {
                align-items: center;
                display: flex;
                justify-content: center;
            }

            .position-ref {
                position: relative;
            }

            .top-right {
                position: absolute;
                right: 10px;
                top: 18px;
            }

            .content {
                text-align: center;
            }

            .title {
                font-size: 84px;
            }

            .links > a {
                color: #636b6f;
                padding: 0 25px;
                font-size: 13px;
                font-weight: 600;
                letter-spacing: .1rem;
                text-decoration: none;
                text-transform: uppercase;
            }

            .m-b-md {
                margin-bottom: 30px;
            }
        </style>
    </head>
    <body>
        <div class="flex-center position-ref full-height">
            @if (Route::has('login'))
                <div class="top-right links">
                    @auth
                        <a href="{{ url('/home') }}">Home</a>
                    @else
                        <a href="{{ route('login') }}">Login</a>

                        @if (Route::has('register'))
                            <a href="{{ route('register') }}">Register</a>
                        @endif
                    @endauth
                </div>
            @endif

            <div class="content">
                <div class="title m-b-md">
                    Laravel
                </div>

                <div class="links">
                    <a href="https://laravel.com/docs">Docs</a>
                    <a href="https://laracasts.com">Laracasts</a>
                    <a href="https://laravel-news.com">News</a>
                    <a href="https://blog.laravel.com">Blog</a>
                    <a href="https://nova.laravel.com">Nova</a>
                    <a href="https://forge.laravel.com">Forge</a>
                    <a href="https://vapor.laravel.com">Vapor</a>
                    <a href="https://github.com/laravel/laravel">GitHub</a>
                </div>
            </div>
        </div>
    </body>
</html>

# web php
//Product Route
Route::get('/products',[ProductController::class,'index'])->name('products.index');
//Form tambah Customer
Route::get('/products/create',[ProductController::class,'create'])->name('products.create');
//Simpan Customer
Route::post('products', [ProductController::class,'store'])->name('products.store');
//Form Edit Customer
Route::get('products/{id}/edit', [ProductController::class,'edit'])->name('products.edit');
//Update custumer
Route::put('products{id}', [ProductController::class,'update'])->name('products.update');
//hapus Customer
Route::delete('products/{id}', [ProductController::class,'destroy'])->name('products.destroy');

# migrations
<?php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

class CreateProductsTable extends Migration
{
    /**
     * Run the migrations.
     *
     * @return void
     */
    public function up()
    {
        Schema::create('products', function (Blueprint $table) {
            $table->bigIncrements('product_id');
            $table->foreignId('categorie_id')->references('categorie_id')->on('categories');
            $table->string('name');
            $table->text('description')->nullable();
            $table->decimal('price', 15, 2);
            $table->integer('stock');
            $table->string('image');
            $table->enum('status', ['available', 'unavailable'])->default('available');
            $table->timestamps();
        });
    }

    /**
     * Reverse the migrations.
     *
     * @return void
     */
    public function down()
    {
        Schema::dropIfExists('products');
    }
}

# controllers
<?php

namespace App\Http\Controllers;

use Illuminate\Http\Request;
use App\Product; //Untuk memanggil model products
use App\Categories; //Untuk memanggil model categories

class ProductController extends Controller
{
    /**
     * Display a listing of the resource.
     *
     * @return \Illuminate\Http\Response
     */
    public function index()
    {
        $products = Product::all();
        return view('products.index', compact('products'));
    }

    /**
     * Show the form for creating a new resource.
     *
     * @return \Illuminate\Http\Response
     */
    public function create()
    {
        $categories = Categories::all();
        return view('products.create', compact('categories'));
    }

    /**
     * Store a newly created resource in storage.
     *
     * @param  \Illuminate\Http\Request  $request
     * @return \Illuminate\Http\Response
     */
    public function store(Request $request)
    {
        $request->validate([
        'name'        => 'required|string|max:255',
        'description' => 'nullable|string',
        'price'       => 'required|numeric|min:0',
        'stock'       => 'required|integer|min:0',
        'image'       => 'nullable|image|mimes:jpg,jpeg,png|max:2048',
        'status'      => 'required|in:available,unavailable',
        'categorie_id'=> 'required',
    ]);

    $image = null;

    if ($request->hasFile('image')) {
        $image = $request->file('image')->store('products', 'public');
    }

    Product::create([
        'name'        => $request->name,
        'description' => $request->description,
        'price'       => $request->price,
        'stock'       => $request->stock,
        'image'       => $image,
        'status'      => $request->status,
        'categorie_id'=> $request->categorie_id,
    ]);

    return redirect()->route('products.index');
}

    /**
     * Display the specified resource.
     *
     * @param  int  $id
     * @return \Illuminate\Http\Response
     */
    public function show($id)
    {
        //
    }

    /**
     * Show the form for editing the specified resource.
     *
     * @param  int  $id
     * @return \Illuminate\Http\Response
     */
    public function edit($id)
    {
        //
    }

    /**
     * Update the specified resource in storage.
     *
     * @param  \Illuminate\Http\Request  $request
     * @param  int  $id
     * @return \Illuminate\Http\Response
     */
    public function update(Request $request, $id)
    {
        //
    }

    /**
     * Remove the specified resource from storage.
     *
     * @param  int  $id
     * @return \Illuminate\Http\Response
     */
    public function destroy($id)
    {
        Products::where('product_id', $id)->delete();
        return redirect()->route('products.index');
    }
}

# 