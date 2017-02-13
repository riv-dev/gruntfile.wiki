#GRUNT LÀ GÌ.
Grunt là 1 công cụ để thiết lập và thực thi các tác vụ hỗ trợ trong phát triển dự án một cách tự động như: biên dịch Less, Sass ra CSS, nén CSS, JS ra Minify, ghép nhiều files thành 1 file. Người ta còn gọi Grunt là một TaskRunner. 

Những dự án nhỏ, có thể làm thủ công các công đoạn trên, nhưng nếu có nhiều công việc cần làm thì thực hiện chúng một cách riêng rẽ đúng là cực hình. Khi đó bạn cần đến GRUNT để thực thi các công cụ đó hoàn toàn tự động.

#TẠI SAO DÙNG GRUNT.
1. Số lượng plugin lớn.
2. Có nhiều forums và nhận được nhiều support từ cộng đồng.
3. Hỗ trợ tốt việc chạy tự động các task.

#DÙNG NHƯ THẾ NÀO
Hai file linh hồn của Grunt là package.json và Gruntfile.js.

- Package.json: Tập tin này được dùng để định nghĩa thông tin dự án, liệt kê các plugin sử dụng kèm theo version vào **devDependencies**.

- Gruntfile.js: Được sử dụng để cấu hình, thực thi các task.


**Dưới đây là một file package.json đơn giản:**

    {
      "name": “MarkupFormat",
      "version": "1.3.0",
      "description": "This is a nice format !",
      "main": "Gruntfile.js",
      "scripts": {
       "test": "echo \"Error: no test specified\" && exit 1"
      },
      "author": "Kouji Iha",
      "license": "BSD-2-Clause",
      "devDependencies": {
        "grunt": "~0.4.4",
        "grunt-contrib-compass": "~0.7.2",
        "grunt-csscomb": "~2.0.1",
        "grunt-combine-media-queries": "~1.0.15",
        "grunt-contrib-watch": "~0.6.1",
        "grunt-browser-sync": "~2.2.0",
        "grunt-contrib-cssmin": "~0.9.0"
      }
    }

**Dưới đây là cách cấu hình một tập tin Gruntfile.js:**

    module.exports = function(grunt) {

 	// Khai báo các plugin trong tập tin package.json
	var pkg = grunt.file.readJSON('package.json');

 	// Cấu hình dự án.
	grunt.initConfig({});

	// Load the plugin.
	grunt.loadNpmTasks('grunt-...');

	// Yêu cầu thực thi tác vụ, tên tác vụ mặc định là 'default'.
	grunt.registerTask('default', ['ten-tac-vu']);

    };

# Cấu hình "grunt.initConfig"

Tôi sẽ dùng một plugin tên "grunt-contrib-watch" để quan sát các thay đổi tập tin SASS và biên dịch sang tập tin file.min.css, cấu hình của plugin đó trong gruntjs.js như sau:

	grunt.initConfig({
		watch: {
			sass:{
				files:['_sass/**/*.scss'],
				tasks:['ten-tac-vu','ten-tac-vu','ten-tac-vu','...'],
				options:{
					nospawn:true
				}
			}
		},
        ten-tac-vu:{
        },
	});


#### GIẢI THÍCH TÁC VỤ WATCH
Ở trên ta dùng "grunt-contrib-watch" để biên dịch thư viện compass(CSS).

task **sass:{}** là tên tuỳ đặt, có thể có  **sass1:{}**, **sass2:{}**,...trong mỗi task, chúng ta có nhiều targets(files,tasks,options...).

Ở đây ta cần biên dịch SASS nên đặt task **sass:{}** để dễ quan sát, ta có thể thêm task có các tên như **CSS**, **JS**,...

Tuỳ mỗi plugin mà chúng ta sẽ có các targets khác nhau.

#### THÊM MỘT VÍ DỤ KHÁC "TÁC VỤ ASSEMBLE"

Để biên dịch mã nguồn hiện tại, dùng tác vụ assemble, **grunt-assemble** là 1 plugin dùng để biên dịch dự án hiện tại.

    assemble: {
      options: {
       assets: "path/folder/assets",
       data:   "path/folder/data.json" 
      },
      dev: {
        options: {
         layout: "path/folder/default-layout.hbs",
         partials: "path/folder/partials/**/*.hbs" 
        },
        files: {
         'dest': ["path/folder/pages/**/*.hbs" ]
        }
      }
    },

**options:**
- Các đường dẫn, file mặc định(hiểu như là default page).
- Các liên kết data.json.
- Các tùy chọn có thể được bỏ qua nếu không cần thiết.

**dev:**
- options: thư mục nguồn, thư mục chứa các file phát triển.
- files: Thư mục đích, thư mục chứa các file sau khi biên dịch như html, css, js.

# Load the plugin "grunt.loadNpmTasks()".
### Ta có 2 cách load các plugin.
#### Cách 1:
Load thủ công

    grunt.loadNpmTasks('grunt-A');
    grunt.loadNpmTasks('grunt-B');
    grunt.loadNpmTasks('grunt-C');
#### Cách 2:
Load bằng vòng lập "for"

    var taskName;
	for(taskName in pkg.devDependencies) {
		if(taskName.substring(0, 6) == 'grunt-') {
			grunt.loadNpmTasks(taskName);
		}
	}
**pkg** là liên kết dữ liệu ta lấy từ tập tin "package.json", biến này ta khai báo trên cùng ngay lúc ta cấu hình **grunt.initConfig**

# Đăng ký, thực thi tác vụ "grunt.registerTask()".

Trong của sổ Terminal, ta chỉ cần gõ "grunt" thì tác vụ "watch" sẽ thực thi, cú pháp như sau:

    // Tên gọi tác vụ mặc định là "Default".
    grunt.registerTask('default', ['watch:sass']);

Hoặc đăng ký thực thi tác vụ theo nhóm, cú pháp như sau:

    // Các tác vụ được nhóm lại với tên "dev".
    grunt.registerTask('dev', ['assemble','watch','ten-tac-vu','...']);

Trong của sổ Terminal, ta chỉ cần gõ "grunt dev" các tác vụ "assemble, watch, ten-tac-vu" lần lượt sẽ được thực thi.

# BONUS

### TẠO 1 TASK ĐƠN GIẢN
Bạn cần thực hiện 3 bước:

1. Cài đặt 1 plugin.
2. Thêm vào Gruntfile.
3. Thêm vào task group nếu cần thiết.

### CÁCH CÀI ĐẶT 1 PLUGIN
Chú ý: trước khi cài đặt plugin, ta phải di chuyển tới thư mục "_dev"

Trong cửa sổ Terminal, gõ:

    npm i grunt-assemble --save-dev
    Hoặc
    npm install grunt-assemble --save-dev


### Các plugin có thể áp dụng:

    grunt-html-sitemap

    grunt-html-build

    grunt-sitemap

    grunt-contrib-concat

    grunt-contrib-copy

    grunt-contrib-imagemin

    grunt-contrib-uglify

    grunt-contrib-cssmin

**Ý nghĩa các tham số mặc định**

expand: Đặt thành true để cho phép các tùy chọn dưới
- cwd: Đường dẫn thư mục làm việc tương đối.
- src: Các tập tin có mối liên hệ tới **cwd**.
- dest: Thư mục làm việc hiện tại.
- ext: ?.
- flatten: Xoá tất cả đường dẫn tương đối, xem như các file nằm trong 1 thu mục gốc duy nhất.

**Giải thích ý nghĩa các tham số viết tắt mặc định**

- src—>source
- dest—>destination
- cwd—>Change Working Directory(Thay đổi thư muc lam việc)
- ext—>extention

**Các ký tự kèm theo:**

Dấu ! có nghĩa là các file và các thư mục (folder) sẽ bị loại trừ. Ví dụ: !complete/** - có nghĩa là các file và các thư mục có trong thư mục "complete" sẽ không được truy cập tới.

Dấu * hiểu đơn giản là ổ đĩa, nơi có chứa các tập tin cần nén. Còn ** nghĩa là các thư mục.

Ví dụ:

    '*',
    '*/**',
    '!dev/template/**',
    '!compile/**',
    '!complete/**'

có nghĩa là tìm soát tất cả các ổ cứng, soát tất cả các thư mục có trong các ổ cứng đó, trừ các thư mục có trong các thư mục complete, complie, dev/template.

