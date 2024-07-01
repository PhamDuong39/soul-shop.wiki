Để thiết kế các bảng cơ sở dữ liệu dành cho các chức năng hoàn trả hàng, tích điểm, level khách hàng, và giảm giá, chúng ta cần xem xét các yêu cầu và mối quan hệ giữa các thực thể liên quan. Dưới đây là các bảng tương ứng với từng chức năng:

### 1. Hoàn trả hàng (Return)

#### Bảng: `Returns`

| Column Name | Data Type | Description |
| --- | --- | --- |
| ReturnID | INT (PK) | Mã duy nhất cho mỗi lần hoàn trả |
| OrderID | INT (FK) | Mã đơn hàng liên quan đến việc hoàn trả |
| CustomerID | INT (FK) | Mã khách hàng hoàn trả hàng |
| ProductID | INT (FK) | Mã sản phẩm được hoàn trả |
| ReturnDate | DATE | Ngày hoàn trả |
| Quantity | INT | Số lượng sản phẩm hoàn trả |
| Reason | VARCHAR(255) | Lý do hoàn trả |
| Status | VARCHAR(50) | Trạng thái của việc hoàn trả (e.g., pending, approved, rejected) |

### 2. Tích điểm (Loyalty Points)

#### Bảng: `LoyaltyPoints`

| Column Name | Data Type | Description |
| --- | --- | --- |
| PointsID | INT (PK) | Mã duy nhất cho mỗi giao dịch tích điểm |
| CustomerID | INT (FK) | Mã khách hàng tích điểm |
| OrderID | INT (FK) | Mã đơn hàng liên quan đến điểm tích luỹ |
| Points | INT | Số điểm được tích lũy |
| TransactionDate | DATE | Ngày giao dịch |

#### Bảng: `CustomerPoints`

| Column Name | Data Type | Description |
| --- | --- | --- |
| CustomerID | INT (PK, FK) | Mã khách hàng |
| TotalPoints | INT | Tổng số điểm hiện có |

### 3. Level khách hàng (Customer Level)

#### Bảng: `CustomerLevel`

| Column Name | Data Type | Description |
| --- | --- | --- |
| LevelID | INT (PK) | Mã cấp độ khách hàng |
| LevelName | VARCHAR(50) | Tên cấp độ (e.g., Silver, Gold, Platinum) |
| MinPoints | INT | Số điểm tối thiểu để đạt cấp độ này |
| DiscountPercentage | DECIMAL(5,2) | Phần trăm giảm giá tương ứng với cấp độ |

#### Bảng: `CustomerLevelAssignment`

| Column Name | Data Type | Description |
| --- | --- | --- |
| CustomerID | INT (PK, FK) | Mã khách hàng |
| LevelID | INT (FK) | Mã cấp độ hiện tại của khách hàng |
| AssignedDate | DATE | Ngày cấp độ được gán |

### 4. Giảm giá (Discounts)

#### Bảng: `Discounts`

| Column Name | Data Type | Description |
| --- | --- | --- |
| DiscountID | INT (PK) | Mã duy nhất cho mỗi mã giảm giá |
| DiscountCode | VARCHAR(50) | Mã giảm giá (e.g., SPRING20) |
| Description | VARCHAR(255) | Mô tả về giảm giá |
| DiscountAmount | DECIMAL(10,2) | Số tiền hoặc phần trăm giảm giá |
| StartDate | DATE | Ngày bắt đầu hiệu lực |
| EndDate | DATE | Ngày kết thúc hiệu lực |
| MinOrderAmount | DECIMAL(10,2) | Số tiền đơn hàng tối thiểu để áp dụng |
| MaxUses | INT | Số lần sử dụng tối đa |

#### Bảng: `CustomerDiscountUsage`

| Column Name | Data Type | Description |
| --- | --- | --- |
| UsageID | INT (PK) | Mã duy nhất cho mỗi lần sử dụng giảm giá |
| CustomerID | INT (FK) | Mã khách hàng |
| DiscountID | INT (FK) | Mã giảm giá được sử dụng |
| OrderID | INT (FK) | Mã đơn hàng liên quan |
| UsageDate | DATE | Ngày sử dụng mã giảm giá |

### Quan hệ giữa các bảng

- `Returns` có quan hệ với `Orders`, `Customers`, và `Products` qua các khóa ngoại.
- `LoyaltyPoints` và `CustomerPoints` có quan hệ với `Customers` qua khóa ngoại.
- `CustomerLevelAssignment` có quan hệ với `CustomerLevel` và `Customers`.
- `Discounts` và `CustomerDiscountUsage` có quan hệ với `Customers` và `Orders`.

Thiết kế này sẽ đảm bảo rằng tất cả các chức năng được mô tả đều được hỗ trợ bởi cơ sở dữ liệu với các quan hệ rõ ràng giữa các bảng.

Dưới đây là cách chuyển đổi các bảng đã thiết kế sang các mô hình (models) trong C#. Mỗi bảng sẽ tương ứng với một lớp (class) trong C#, với các thuộc tính tương ứng với các cột trong bảng.

### 1. `Returns` Model

csharp

Copy code

`public class Return { public int ReturnID { get; set; } public int OrderID { get; set; } public int CustomerID { get; set; } public int ProductID { get; set; } public DateTime ReturnDate { get; set; } public int Quantity { get; set; } public string Reason { get; set; } public string Status { get; set; } // Navigation properties public Order Order { get; set; } public Customer Customer { get; set; } public Product Product { get; set; } }`

### 2. `LoyaltyPoints` Model

csharp

Copy code

`public class LoyaltyPoint { public int PointsID { get; set; } public int CustomerID { get; set; } public int OrderID { get; set; } public int Points { get; set; } public DateTime TransactionDate { get; set; } // Navigation properties public Customer Customer { get; set; } public Order Order { get; set; } }`

### `CustomerPoints` Model

csharp

Copy code

`public class CustomerPoints { public int CustomerID { get; set; } public int TotalPoints { get; set; } // Navigation properties public Customer Customer { get; set; } }`

### 3. `CustomerLevel` Model

csharp

Copy code

`public class CustomerLevel { public int LevelID { get; set; } public string LevelName { get; set; } public int MinPoints { get; set; } public decimal DiscountPercentage { get; set; } }`

### `CustomerLevelAssignment` Model

csharp

Copy code

`public class CustomerLevelAssignment { public int CustomerID { get; set; } public int LevelID { get; set; } public DateTime AssignedDate { get; set; } // Navigation properties public Customer Customer { get; set; } public CustomerLevel CustomerLevel { get; set; } }`

### 4. `Discounts` Model

csharp

Copy code

`public class Discount { public int DiscountID { get; set; } public string DiscountCode { get; set; } public string Description { get; set; } public decimal DiscountAmount { get; set; } public DateTime StartDate { get; set; } public DateTime EndDate { get; set; } public decimal MinOrderAmount { get; set; } public int MaxUses { get; set; } }`

### `CustomerDiscountUsage` Model

csharp

Copy code

`public class CustomerDiscountUsage { public int UsageID { get; set; } public int CustomerID { get; set; } public int DiscountID { get; set; } public int OrderID { get; set; } public DateTime UsageDate { get; set; } // Navigation properties public Customer Customer { get; set; } public Discount Discount { get; set; } public Order Order { get; set; } }`

### Các lớp liên quan (liên kết với các bảng khác)

csharp

Copy code

`public class Order { public int OrderID { get; set; } // Các thuộc tính khác liên quan đến đơn hàng } public class Customer { public int CustomerID { get; set; } // Các thuộc tính khác liên quan đến khách hàng } public class Product { public int ProductID { get; set; } // Các thuộc tính khác liên quan đến sản phẩm }`

### Kết hợp với Entity Framework

Nếu bạn sử dụng Entity Framework (EF) để làm ORM, bạn có thể cấu hình các mối quan hệ và bảng trong DbContext của mình như sau:

csharp

Copy code

```csharp
public class ApplicationDbContext : DbContext { public DbSet<Return> Returns { get; set; } public DbSet<LoyaltyPoint> LoyaltyPoints { get; set; } public DbSet<CustomerPoints> CustomerPoints { get; set; } public DbSet<CustomerLevel> CustomerLevels { get; set; } public DbSet<CustomerLevelAssignment> CustomerLevelAssignments { get; set; } public DbSet<Discount> Discounts { get; set; } public DbSet<CustomerDiscountUsage> CustomerDiscountUsages { get; set; } protected override void OnModelCreating(ModelBuilder modelBuilder) { // Configure relationships and keys modelBuilder.Entity<CustomerPoints>() .HasKey(cp => cp.CustomerID); modelBuilder.Entity<CustomerLevelAssignment>() .HasKey(cla => new { cla.CustomerID, cla.LevelID }); modelBuilder.Entity<CustomerDiscountUsage>() .HasKey(cdu => cdu.UsageID); // Define foreign key relationships, etc. modelBuilder.Entity<Return>() .HasOne(r => r.Order) .WithMany() .HasForeignKey(r => r.OrderID); modelBuilder.Entity<Return>() .HasOne(r => r.Customer) .WithMany() .HasForeignKey(r => r.CustomerID); modelBuilder.Entity<Return>() .HasOne(r => r.Product) .WithMany() .HasForeignKey(r => r.ProductID); modelBuilder.Entity<LoyaltyPoint>() .HasOne(lp => lp.Customer) .WithMany() .HasForeignKey(lp => lp.CustomerID); modelBuilder.Entity<LoyaltyPoint>() .HasOne(lp => lp.Order) .WithMany() .HasForeignKey(lp => lp.OrderID); modelBuilder.Entity<CustomerLevelAssignment>() .HasOne(cla => cla.Customer) .WithMany() .HasForeignKey(cla => cla.CustomerID); modelBuilder.Entity<CustomerLevelAssignment>() .HasOne(cla => cla.CustomerLevel) .WithMany() .HasForeignKey(cla => cla.LevelID); modelBuilder.Entity<CustomerDiscountUsage>() .HasOne(cdu => cdu.Customer) .WithMany() .HasForeignKey(cdu => cdu.CustomerID); modelBuilder.Entity<CustomerDiscountUsage>() .HasOne(cdu => cdu.Discount) .WithMany() .HasForeignKey(cdu => cdu.DiscountID); modelBuilder.Entity<CustomerDiscountUsage>() .HasOne(cdu => cdu.Order) .WithMany() .HasForeignKey(cdu => cdu.OrderID); base.OnModelCreating(modelBuilder); } }
```

Thiết lập này sẽ giúp bạn quản lý cơ sở dữ liệu một cách hiệu quả và rõ ràng, đảm bảo rằng các mối quan hệ giữa các bảng được duy trì một cách chặt chẽ.