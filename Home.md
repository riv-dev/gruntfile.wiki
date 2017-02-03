#GRUNTFILE LÀ GÌ.
Grunt là 1 công cụ để build code cũng như tự động thực thi các task lặp đi lặp lại (task runner). Công việc của task runner có thể kể đến như nén, biên dịch các file scss, javascript.

Nếu bạn đang viết những ứng dụng Javascript hoặc đang phát triển một trang Web, bạn sẽ cần đến các công cụ giúp bạn một số việc như minify css, js, hoặc biên dịch scss, coffeescript, v.v… 

Những dự án nhỏ, có thể làm thủ công các công đoạn trên, nhưng nếu có nhiều công việc cần làm thì thực hiện chúng một cách riêng rẽ đúng là cực hình. Khi đó bạn cần đến GRUNT để thực thi các công cụ đó hoàn toàn tự động.

#TẠI SAO DÙNG GRUNTFILE.
1. Số lượng plugin lớn.
2. Hỗ trợ tốt việc chạy tự động các task.
3. Thay đổi mục đích công việc một cách nhanh chóng.

#DÙNG NHƯ THẾ NÀO
Hai file linh hồn của Grunt là package.json và Gruntfile.js.

- Package.json: Tập tin này được dùng để định nghĩa thông tin dự án, liệt kê các plugin sử dụng vào task **devDependencies**.

- Gruntfile.js: Được sử dụng để cấu hình, kiểm soát, thực thi các task.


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

**Dưới đây là một file Gruntfile.js đơn giản:**

    module.exports = function(grunt) {

	var pkg = grunt.file.readJSON('package.json');
	grunt.initConfig({
		compass: {
			dist: {
				options:{
					config:'_compass/config.rb',
					bundleExec:true
				}
			}
		},
		watch: {
			sass:{
				files:['_sass/**/*.scss'],
				tasks:['compass','cmq','cssmin'],
				options:{
					nospawn:true
				}
			}
		},
		cmq:{
			options:{
				log:false
			},
			dynamic:{
				expand:true,
				cwd:'../common/css/',
				src:['**/*.css'],
				dest:'../common/css/'
			}

		},
		csscomb:{
			dev:{
				expand:true,
				cwd:'../common/css/',
				src:['**/*.css'],
				dest:'../common/css/'
			}
		},
		cssmin: {
			minify: {
				expand: true,
				cwd: '../common/css/',
				src: ['**/*.css', '!**/*.min.css'],
				dest: '../common/css/',
				ext: '.min.css'
			}
		},
		browserSync: {
			dev: {
				bsFiles: {
					src : [
						'../common/css/*.css',
						'../**/*html',
					]
				},
				options: {
					watchTask: true,
					watchOptions: {
						ignoreInitial: true
					},
					server: 'pathRoot',
					startPath: 'domain/path',
					notify: {
						styles: ['display: none','background-color: #1B2032']
					}
				}
			}
		}

	});
	var taskName;
	for(taskName in pkg.devDependencies) {
		if(taskName.substring(0, 6) == 'grunt-') {
			grunt.loadNpmTasks(taskName);
		}
	}
	grunt.registerTask('default', ['browserSync','watch:sass']);
	grunt.registerTask('eatwarnings', function() {
			grunt.warn = grunt.fail.warn = function(warning) {
					grunt.log.error(warning);
			};
	});

    };

#TIẾN TRÌNH WATCH
Để biên dịch thư viện compass(CSS), dùng tiến trình watch, **grunt-watch** là 1 plugin dùng để build thư viện compass.

Tiến trình này dùng để theo dõi các thay đổi trong file SASS và export file nén css.

    watch: {
        sass:{
            files:['_sass/**/*.scss'],
            tasks:['compass','cmq','cssmin'],
            options:{
                nospawn:true
            }
        }
    }

task **sass:{}** là tên tuỳ đặt, có thể có  **sass1:{}**, **sass2:{}**,...trong mỗi task, chúng ta có nhiều targets(files,tasks,options...).

Tuỳ mỗi plugin mà chúng ta sẽ có các targets khác nhau.

#TIẾN TRÌNH UGLIFY
Để biên dịch/nén file JS, dùng tiến trình uglify,**grunt-contrib-uglify** là 1 plugin dùng để build thư viện JS. 

    uglify: {
	options: {
	 banner: '/*! <%= pkg.name %> <%= grunt.template.today("yyyy-mm-dd") %> */\n'
	},
        build: {
         src: 'src/<%= pkg.name %>.js',
         dest: 'build/<%= pkg.name %>.min.js'
        }
    }

#TIẾN TRÌNH ASSEMBLE

Để biên dịch mã nguồn hiện tại, dùng tiến trình assemble, **grunt-assemble** là 1 plugin dùng để biên dịch dự án hiện tại.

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
    }

**options:**
- Các đường dẫn, file mặc định(hiểu như là default page).
- Các liên kết data.json.
- Các tùy chọn có thể được bỏ qua nếu không cần thiết.

**dev:**
- options: thư mục các file phát triển.
- files: Thư mục chứa các file sau khi biên dịch như html, css, js.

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

##CÁCH CÀI ĐẶT 1 PLUGIN
Trong cửa sổ Terminal, gõ:

    npm i grunt-assemble --save-dev
    npm install grunt-contrib-watch --save-dev

    ----------------------
    Chú ý: trước khi cài đặt plugin, ta phải di chuyển tới thư mục "_dev"
Sau khi cài đặt xong, ta phải khai báo tên plugin này trong file package.json, cách khai báo như sau:

    "devDependencies": {
      "grunt-ten-plugin": "~version",
      ...
    }

Cách biết version của plugin:
Sau khi cài đặt xong, của sổ terminal sẽ cho ta biết phiên bản của plugin đó.<br>
![](https://raw.githubusercontent.com/riv-dev/gruntfile/master/images/gr01.png)<br>

##Các plugin có thể áp dụng:

    grunt-html-sitemap

    grunt-html-build

    grunt-sitemap

    grunt-contrib-concat

    grunt-contrib-copy

    grunt-contrib-imagemin

    grunt-contrib-uglify

    grunt-contrib-cssmin

