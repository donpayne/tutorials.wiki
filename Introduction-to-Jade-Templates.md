# What is a Template Engine?
First let's explain the MVC pattern.  MVC stands for Model (data), View (presentation), Controller (logic).  The idea is to create a separation of concerns.  A template engine focuses on abstracting the responsibility of presenting the view that the user will interact with.  It is very important to strictly separate the presentation from the logic!  

The template engine merely provides the developer a method to cleanly present data from the model so that the code used to manipulate the DOM does not get intermingled with model data or business logic.  This makes it much easier to maintain complex business logic and model data because the code is more focused. Another benefit is that templates are reusable.  Reusing code reduces redundancy and the errors associated with code that that is copied  or not maintained in all of its instances.

A few recommendations to get the most out of Jade
- Create a jade layout to handle all markup that every page will consume.
- Create jade files for each route that will inherit the layout markup.
- Create jade fragments that can be included as needed (i.e., headers, footers, etc)
- Create client-side jade fragments to render changes to the DOM
- Pass data to the template that is clean and ready to present
- NEVER EDIT THE DOM DIRECTLY, NO MATTER HOW SMALL THE CHANGE!!!

## Installing Jade
Install Jade in your project directory via NPM.
```
npm install jade --save
```

## Configuring your Server
In your main app.js file require the jade module and set it as your default template engine.
```javascript
var jade = require('jade');

app.set('view engine', 'jade');
app.set('views', __dirname + '/app/views');
```

## The Layout
Setup a layout.jade file with all of the boilerplate markup, styles and javascript that will be consumed by all of your pages.
```javascript

doctype html
html(lang="en")
	head

		//- Basic Page Needs
		//- ==================================================
		meta(charset="utf-8")
		meta(http-equiv="x-ua-compatible" content="ie=edge")
		meta(http-equiv="Content-Type" content="text/html; charset=UTF-8")
		meta(http-equiv="Cache-control" content="public")
		meta(name="viewport" content="width=device-width, initial-scale=1.0")
		meta(name="description" content="Don Payne - MongoDB Express JQuery Node.js Template.")
		meta(name="keywords" content="don payne, node, express, jade, mongo, jquery, responsive, bootstrap, font awesome, html5, css3, less")
		meta(name="author" content="Don Payne")
		//- The above meta tags *must* come first in the head; any other head content must come *after* these tags

		title= title
		link(rel="shortcut icon" href="/img/favicon-32x32.png")
		link(rel="apple-touch-icon" href="/img/apple-icon-57x57.png")
		link(rel="apple-touch-icon" sizes="72x72" href="/img/apple-icon-72x72.png")
		link(rel="apple-touch-icon" sizes="114x114" href="/img/apple-icon-114x114.png")

		//- CSS
		//- ==================================================
		link(rel="stylesheet" media="all" href="http://fonts.googleapis.com/css?family=Raleway:400,100,200,300,600,700,500")
		link(rel="stylesheet" media="all" href="https://maxcdn.bootstrapcdn.com/bootstrap/3.3.5/css/bootstrap.min.css")
		link(rel="stylesheet" media="all" href="https://maxcdn.bootstrapcdn.com/bootstrap/3.3.5/css/bootstrap-theme.min.css")
		link(rel="stylesheet" media="all" href="https://maxcdn.bootstrapcdn.com/font-awesome/4.3.0/css/font-awesome.min.css")

		block styles

	body

		include ./includes/header.jade

		block content

		include ./includes/footer.jade	

		//- Javascript
		//- ==================================================
		mixin ie(condition)
			!= "<!--[" + condition + "]> -->"
			block
			!= "<!-- <![endif]-->"

		+ie('if lt IE 9')
			script(src="https://ajax.googleapis.com/ajax/libs/jquery/1.11.3/jquery.min.js")
			script.
				if (typeof jQuery === 'undefined')
				{
					document.open();
					document.write('<script src="/js/bower_components/jquery/dist/jquery-1.11.3.min.js">\x3C/script>');
					document.close();
				}

		+ie('if gte IE 9')
			script(src="https://ajax.googleapis.com/ajax/libs/jquery/2.1.4/jquery.min.js")
			script.
				if (typeof jQuery === 'undefined')
				{
					document.open();
					document.write('<script src="/js/bower_components/jquery/dist/jquery.min.js">\x3C/script>');
					document.close();
				}

		script(src="https://maxcdn.bootstrapcdn.com/bootstrap/3.3.5/js/bootstrap.min.js")
		script.
			if (typeof $().emulateTransitionEnd !== 'function')
			{
				document.open();
				document.write('<script src="/js/bower_components/bootstrap/dist/js/bootstrap.min.js">\x3C/script>');
				document.close();
			}

		script(src="https://cdnjs.cloudflare.com/ajax/libs/underscore.js/1.8.3/underscore-min.js")
		script.
			if (typeof _ === 'undefined')
			{
				document.open();
				document.write('<script src="/js/bower_components/underscore/underscore-min.js">\x3C/script>');
				document.close();
			}

		//- HTML5 Shim and Respond.js IE8 support of HTML5 elements and media queries
		//- WARNING: Respond.js doesn't work if you view the page via file:
		+ie('if lt IE 9')
			script(src="https://oss.maxcdn.com/html5shiv/3.7.2/html5shiv.min.js")
			script(src="https://oss.maxcdn.com/respond/1.4.2/respond.min.js")
			script(src="https://oss.maxcdn.com/excanvas/r3/excanvas.compiled.js")

		//- Retina Images
		script.
			if ((window.devicePixelRatio === undefined? 1 : window.devicePixelRatio) > 1)
				document.cookie='HTTP_IS_RETINA=1;path=/';
				
		block scripts
```

## Site Pages
Now that our layout is complete we only need to add markup, styles and javascript that will be specific to each page on our site.
```
extends ./layout.jade

block styles
	link(rel="stylesheet" href="/css/animations.css")
	link(rel="stylesheet" href="/css/flaticon.css")
	link(rel="stylesheet" href="/css/owl.carousel.css")
	link(rel="stylesheet" href="/css/owl.theme.css")
	link(rel="stylesheet" href="/css/style.min.css")
	link(rel="stylesheet" href="/colors/blue.css" id="colors")

block content

	//- Facebook Source
	//- ==================================================
	#fb-root
	script.
		(function (d, s, id) 
		{
			var js, fjs = d.getElementsByTagName(s)[0];
			if (d.getElementById(id)) return;
			js = d.createElement(s); js.id = id;
			js.src = "//connect.facebook.net/en_US/all.js#xfbml=1";
			fjs.parentNode.insertBefore(js, fjs);
		}(document, 'script', 'facebook-jssdk'));

	//- Loader
	//- ==================================================
	#page-loader

	//- Header
	//- ==================================================
	header#nav-content.vertical-nav(class="nav-white")

		//- Logo
		.my-logo
			a(href="#profile")
				img(src="img/my-photo.jpg", alt="")
		
		//- Navigation
		ul.menu(class=["nav","me-nav"])
			li.menu-item(class="active")
				a(href="#profile")
					span: |Profile
					i.fa(class="fa-user")
			li.menu-item
				a(href="#resume")
					span: |Resume
					i.fa(class="fa-pencil")
			li.menu-item
				a(href="#portfolio")
					span: |Portfolio
					i.fa(class="fa-desktop")
			li.menu-item
				a(href="#blog")
					span: |Latest Posts
					i.fa(class="fa-comment")
			li.menu-item
				a(href="#contact")
					span: |Contact
					i.fa(class="fa-phone")
		
		//- Copyright
		span.copyright(class="hidden-md")
			|© 2015&nbsp;
			b: |Don Payne
			|.

	//- Page Content
	//- ==================================================
	#page-content

		//- Profile
		section#profile.black
		
			//- Background photo
			#profile-bg.editable-alpha(data-alpha="40"): img(src="img/backgrounds/background-image.jpg", alt="")

			//- Video Background Player
			#profile-bg-player.player(data-property="{videoURL:'https://www.youtube.com/watch?v=6D-A6CL3Pv8',containment:'#profile',startAt:16,stopAt:200,mute:true,autoPlay:true,loop:true,showControls:false,opacity:0.35}")
		
			.content(class=["padded","dark"])
			
				//- Top Bar
				.top-bar
				
					//- Social media
					.pull-left
						span.hiddend-sm(class="hidden-xs"): |Check my social media!&nbsp;&nbsp;&nbsp;&nbsp;
						ul.social-icons(class="si-pull-up")
							li: a(href="#"): i.fa(class="fa-facebook")
							li: a(href="#"): i.fa(class="fa-twitter")
							li: a(href="#"): i.fa(class="fa-google-plus")
					
					//- URL
					.pull-right
						a(href="https://github.com/donpayne",class="hidden-xs"): |github.com/donpayne
			
				//- Profile Content
				.profile-content
					h1.short: |Don Payne
					h5
						|I am a&nbsp;
						span.text-primary: |professional
						|&nbsp;web application developer.
					a.btn(href="https://github.com/donpayne/cv", class="btn-primary", target="_blank"): |Download my CV
					a.btn(href="#contact", class="btn-default"): |Contact me
				
				//- Bottom Bar
				.bottom-bar(class=["profile-bottom-bar","hidden-xs"])
				
					//- Contact List
					ul.list-inline
						li
							i.inline-icon(class=["icon-before-and-after","text-primary","fa","fa-map-marker"])
							|Located in Riverton, UT 84096, USA
						li
							i.inline-icon(class=["icon-before-and-after","text-primary","fa","fa-comment"])
							a(href="#"): |don.carlynn@gmail.com
						li
							i.inline-icon(class=["icon-before-and-after","text-primary","fa","fa-phone"])
							|801.231.1678
		
		//- Resume
		section#resume
		
			.content(class=["dimmed-effect","padded-short"])
				.row
					.col-lg-4

						//- Box - About Me
						.resume-box(class=["animated","slide-in-top"])
							h3: |Who am I?
							each trait, i in resume.traits
								p(class="#{(i == 0)? 'lead' : ''}")
									= trait.description
							a.btn(href="#portfolio", class="btn-black"): |See my portfolio
							a.btn(href="#contact", class="btn-default"): |Contact me
						
						//- Box - Skills & Attributes
						.resume-box(class=["animated","slide-in-left","appear-second"])
							h3: |Skills &amp; Attributes
							each skill in resume.skills
								.skill
									span.skill-name= skill.title + ' (' + skill.description + ')'
									.skill-bar(class="sb-green")
										-var n = 0;
										while (n < 4)
											if (n < skill.rate)
												.skill-rate-on
											else
												.skill-rate-off
											-n += 1;
					
					.col-md-6(class="col-lg-4")
					
						//- Box - Specialities
						.resume-box(class=["animated","slide-in-right"])
							h3: |My Specialties
							each spec in resume.specialties
								.speciality
									i.speciality-icon(class=["text-red", spec.icon])
									.speciality-content
										h5.short= spec.title
										p.speciaity-description= spec.description
						
						//- Box - Education & Training
						.resume-box(class=["animated","slide-in-left"])
							h3: |Education &amp; Training
							.timeline
								each edu in resume.education
									.timeline-event(class="te-yellow")
										.event-date= edu.period
										.event-name= edu.title
										.event-description= edu.description
					
					.col-md-6(class="col-lg-4")
					
						//- Box - Languages
						.resume-box(class=["animated","slide-in-right","appear-second"])
							h3: |Software Languages
							each lang in resume.languages
								.skill
									span.skill-name= lang.title
									.skill-bar(class="sb-orange")
										-var n = 0;
										while (n < 4)
											if (n < lang.rate)
												.skill-rate-on
											else
												.skill-rate-off
											-n += 1;
						
						//- Box - Interests
						.resume-box(class=["animated","slide-in-bottom"])
							h3: |Hobbies &amp; Interests
							ul.list-group
							each inter in resume.interests
								li.list-group-item= inter.title
		
		//- Portfolio
		section#portfolio
		
			//- Projects Holder
			.projects-holder(class="black","dark","clearfix")

				//- Single Project 
				.single-project(class=["animated","fade-in"])
					.project-image: img(src="img/portfolio/project_01.jpg", alt="")
					.project-mask
						.project-info
							.project-title: |Swimming Pool
							.project-caption(class="text-blue"): |Webdesgin
							.project-buttons
								a.btn(href="#", class=["ajax-portfolio-link","btn-blue","btn-sm"]): |View it
								a.btn(href="#", target="_blank", class=["btn-default","btn-sm"]): |Online version
				//- Single Project 
				.single-project(class=["animated","fade-in","appear-third"])
					.project-image: img(src="img/portfolio/project_02.jpg", alt="")
					.project-mask
						.project-info
							.project-title: |Shopping Mall
							.project-caption(class="text-yellow"): |Webdesgin / Webdevelopment
							.project-buttons
								a.btn(href="#", class=["ajax-portfolio-link","btn-yellow","btn-sm"]): |View it
								a.btn(href="#", target="_blank", class=["btn-default","btn-sm"]): |Online version
				//- Single Project 
				.single-project(class=["animated","fade-in","appear-second"])
					.project-image: img(src="img/portfolio/project_03.jpg", alt="")
					.project-mask
						.project-info
							.project-title: |Animal Charity
							.project-caption(class="text-green"): |Corporate Identity
							.project-buttons
								a.btn(href="#", class=["ajax-portfolio-link","btn-green","btn-sm"]): |View it
								a.btn(href="#", target="_blank", class=["btn-default","btn-sm"]): |Online version
				//- Single Project 
				.single-project(class=["animated","fade-in","appear-fourth"])
					.project-image: img(src="img/portfolio/project_04.jpg", alt="")
					.project-mask
						.project-info
							.project-title: |Be Pregnant
							.project-caption(class="text-red"): |Webdesgin / Corporate Identity
							.project-buttons
								a.btn(href="#", class=["ajax-portfolio-link","btn-red","btn-sm"]): |View it
								a.btn(href="#", target="_blank", class=["btn-default","btn-sm"]): |Online version
				//- Single Project 
				.single-project(class=["animated","fade-in"])
					.project-image: img(src="img/portfolio/project_05.jpg", alt="")
					.project-mask
						.project-info
							.project-title: |Booking Store
							.project-caption(class="text-green"): |Webdesgin / Webdevelopment
							.project-buttons
								a.btn(href="#", class=["ajax-portfolio-link","btn-green","btn-sm"]): |View it
								a.btn(href="#", target="_blank", class=["btn-default","btn-sm"]): |Online version
				//- Single Project 
				.single-project(class=["animated","fade-in","appear-second"])
					.project-image: img(src="img/portfolio/project_06.jpg", alt="")
					.project-mask
						.project-info
							.project-title: |Social Media App
							.project-caption(class="text-orange"): |App Design
							.project-buttons
								a.btn(href="#", class=["ajax-portfolio-link","btn-orange","btn-sm"]): |View it
								a.btn(href="#", target="_blank", class=["btn-default","btn-sm"]): |Online version
				//- Single Project 
				.single-project(class=["animated","fade-in","appear-fourth"])
					.project-image: img(src="img/portfolio/project_07.jpg", alt="")
					.project-mask
						.project-info
							.project-title: |Medical Business
							.project-caption(class="text-blue"): |Webdesgin / Corporate Identity
							.project-buttons
								a.btn(href="#", class=["ajax-portfolio-link","btn-blue","btn-sm"]): |View it
								a.btn(href="#", target="_blank", class=["btn-default","btn-sm"]): |Online version
				//- Single Project 
				.single-project(class=["animated","fade-in","appear-third"])
					.project-image: img(src="img/portfolio/project_08.jpg", alt="")
					.project-mask
						.project-info
							.project-title: |Piece of cake!
							.project-caption(class="text-orange"): |Webdesgin / Webdevelopment
							.project-buttons
								a.btn(href="#", class=["ajax-portfolio-link","btn-orange","btn-sm"]): |View it
								a.btn(href="#", target="_blank", class=["btn-default","btn-sm"]): |Online version
			
			//- Ajax Project Details
			.project-content
		
		//- Blog
		section#blog
			.content(class="padded")
				.row
					.col-lg-12
						
						//- Post Carousel
						.post-carousel(class=["animated","slide-in-top"])
							//- Single Post
							article.post(class="post-carousel-item")
								.post-image: img(src="img/blog/post_01.jpg", alt="")
								.post-content-holder
									.post-content
										.post-info(class="clearfix")
											span.post-date: |31 August, 2015
											.post-meta
												span
													i.fa(class="fa-comment")
													a(href="#"): |0 comments
												span
													i.fa(class="fa-tag")
													a(href="#"): |SiteLayout
										.post-text
											h3: a(href="https://github.com/donpayne/tutorials/wiki/Introduction-to-Building-Website-Layouts"): |Introduction to Building Website Layouts
											p.lead: |Analyzing Layouts
											|Many sites have common layout elements.
											ul
												li: |Primary Navigation
												li: |Secondary Navigation
												li: |Logo or Title
												li: |Hero or Featured Content
												li: |Main Content
												li: |Footer
											a.btn(href="https://github.com/donpayne/tutorials/wiki/Introduction-to-Building-Website-Layouts", class=["btn-primary","btn-sm"]): |Read more
							//- Single Post
							article.post(class="post-carousel-item")
								.post-image: img(src="img/blog/post_02.jpg", alt="")
								.post-content-holder
									.post-content
										.post-info(class="clearfix")
											span.post-date: |22 May, 2014
											.post-meta
												span
													i.fa(class="fa-comment")
													a(href="#"): |4 comments
												span
													i.fa(class="fa-tag")
													a(href="#"): |Webdesign
										.post-text
											h3: a(href="#"): |Brand New PC
											p.lead: |Per sint eirmod expetenda te. Pro ne essent.
											p: |Per ea tibique fabellas electram. Ea aliquam corpora vis. Ne quot civibus atomorum quo.
											a.btn(href="#", class=["btn-primary","btn-sm"]): |Read more
							//- Single Post
							article.post(class="post-carousel-item")
								.post-image: img(src="img/blog/post_03.jpg", alt="")
								.post-content-holder
									.post-content
										.post-info(class="clearfix")
											span.post-date: |22 May, 2014
											.post-meta
												span
													i.fa(class="fa-comment")
													a(href="#"): |4 comments
												span
													i.fa(class="fa-tag")
													a(href="#"): |Webdesign
										.post-text
											h3: a(href="#"): |To be or not to be?
											p.lead: |Per sint eirmod expetenda te. Pro ne essent.
											p: |Per ea tibique fabellas electram. Ea aliquam corpora vis. Ne quot civibus atomorum quo.
											a.btn(href="#", class=["btn-primary","btn-sm"]): |Read more
							//- Single Post
							article.post(class="post-carousel-item")
								.post-image: img(src="img/blog/post_04.jpg", alt="")
								.post-content-holder
									.post-content
										.post-info(class="clearfix")
											span.post-date: |22 May, 2014
											.post-meta
												span
													i.fa(class="fa-comment")
													a(href="#"): |4 comments
												span
													i.fa(class="fa-tag")
													a(href="#"): |Webdesign
										.post-text
											h3: a(href="#"): |New Software for my company
											p.lead: |Per sint eirmod expetenda te. Pro ne essent.
											p: |Per ea tibique fabellas electram. Ea aliquam corpora vis. Ne quot civibus atomorum quo.
											a.btn(href="#", class=["btn-primary","btn-sm"]): |Read more
							//- Single Post
							article.post(class="post-carousel-item")
								.post-image: img(src="img/blog/post_05.jpg", alt="")
								.post-content-holder
									.post-content
										.post-info(class="clearfix")
											span.post-date: |22 May, 2014
											.post-meta
												span
													i.fa(class="fa-comment")
													a(href="#"): |4 comments
												span
													i.fa(class="fa-tag")
													a(href="#"): |Webdesign
										.post-text
											h3: a(href="#"): |Awesome Seattle Cycle Trip
											p.lead: |Per sint eirmod expetenda te. Pro ne essent.
											p: |Per ea tibique fabellas electram. Ea aliquam corpora vis. Ne quot civibus atomorum quo.
											a.btn(href="#", class=["btn-primary","btn-sm"]): |Read more
							//- Single Post
							article.post(class="post-carousel-item")
								.post-image: img(src="img/blog/post_06.jpg", alt="")
								.post-content-holder
									.post-content
										.post-info(class="clearfix")
											span.post-date: |22 May, 2014
											.post-meta
												span
													i.fa(class="fa-comment")
													a(href="#"): |4 comments
												span
													i.fa(class="fa-tag")
													a(href="#"): |Webdesign
										.post-text
											h3: a(href="#"): |Brand new PC
											p.lead: |Per sint eirmod expetenda te. Pro ne essent.
											p: |Per ea tibique fabellas electram. Ea aliquam corpora vis. Ne quot civibus atomorum quo.
											a.btn(href="#", class=["btn-primary","btn-sm"]): |Read more
							//- Single Post
							article.post(class="post-carousel-item")
								.post-image: img(src="img/blog/post_07.jpg", alt="")
								.post-content-holder
									.post-content
										.post-info(class="clearfix")
											span.post-date: |22 May, 2014
											.post-meta
												span
													i.fa(class="fa-comment")
													a(href="#"): |4 comments
												span
													i.fa(class="fa-tag")
													a(href="#"): |Webdesign
										.post-text
											h3: a(href="#"): |To be or not to be?
											p.lead: |Per sint eirmod expetenda te. Pro ne essent.
											p: |Per ea tibique fabellas electram. Ea aliquam corpora vis. Ne quot civibus atomorum quo.
											a.btn(href="#", class=["btn-primary","btn-sm"]): |Read more

						//- End Of Section
						.end-of-section

							//- Left Caption
							.pull-left
								span.hiddend-sm(class="hidden-xs"): |Would you like to check all of my posts? &nbsp; &nbsp;
								a.btn(href="#", class=["btn-black","btn-sm"]): |Check my Blog Page!

							//- Post Carousel Navigation
							.post-carousel-control
								a.post-carousel-prev(href="#"): |Previous
								a.post-carousel-next(href="#"): |Next

		//- Contact
		section#contact.black
		
			//- Google Map
			#google-map.animated(class="zoom-out")
			
			//- Contact Content
			.content(class=["contact-content","padded","dark","animated","slide-in-left"])
				i.title-icon(class=["text-primary","flaticon-speech43"])
				h2: |Do you want to hire me?

				//- Contact List
				ul.list-unstyled(class="list-unstyled-icons")
					li
						i.inline-icon(class=["icon-before-and-after","text-primary","fa","fa-map-marker"])
						|Located in:
						br
						|Riverton, UT 84096, USA
					li
						i.inline-icon(class=["icon-before-and-after","text-primary","fa","fa-comment"])
						a(href="#"): |don.carlynn@gmail.com
					li
						i.inline-icon(class=["icon-before-and-after","text-primary","fa","fa-phone"])
						a(href="#"): |801.231.1678
				br
				br
				p: a.btn(href="#", class="btn-primary"): |Download my CV

				//- Bottom Bar
				.bottom-bar(class="contact-bottom-bar")
					.row
						.col-md-12(class="col-lg-6")
							h5: |Check my social media!

							//- Social Icons
							ul.social-icons(class="medium")
								li: a(href="#"): i.fa(class="fa-facebook")
								li: a(href="#"): i.fa(class="fa-twitter")
								li: a(href="#"): i.fa(class="fa-google-plus")
						.col-md-12(class="col-lg-6")
							h5: |Like Me on Facebook!

							//- Like Button
							.fb-like(data-href="https://www.facebook.com/don.payne.5477", data-layout="button_count", data-action="like", data-show-faces="false", data-share="false")
			
			//- Contact Form
			#contact-form-holder.dark
				.contact-form-trigger(class=["animated","slide-in-right","appear-second"]): i.flaticon-mail21
				form#contact-form(role="form", method="post")
					.form-group
						label: |Name:
						input#name.form-control(type="text", name="name", placeholder="Enter your name", required)
					.form-group
						label: |Email:
						input#email.form-control(type="email", name="email", placeholder="Enter your email", required)
					.form-group
						label: |Message:
						textarea#message.form-control(rows="3")
					button.btn(type="submit", class="btn-default")
						|Submit
						i.icon-after(class=["fa","fa-chevron-right"])

block scripts
	script(src="/_components/cookies.js")
	script(src="/js/jade-runtime.js")
	script(src="/js/jade-templates.js")
	script(src="/js/jquery.pubsub.js")

	script(src="http://cdnjs.cloudflare.com/ajax/libs/jquery-easing/1.3/jquery.easing.min.js")
	script(src="https://maps.googleapis.com/maps/api/js")
	script(src="/js/page-loader.min.js")
	script(src="/js/jquery.validate.min.js")
	script(src="/js/jquery.localscroll-1.2.7-min.js")
	script(src="/js/jquery.scrollTo-1.4.3.1-min.js")
	script(src="/js/jquery.fitvids.js")
	script(src="/js/jquery.appear.js")
	script(src="/js/waypoints.min.js")
	script(src="/js/owl.carousel.min.js")
	script(src="/js/jquery.mb.YTPlayer.min.js")

	//- Custom Script
	script(src="/js/custom.js")
	script(src="/js/GoogleMap-dark.js")

	//- Video Background
	script.
		$("#profile-bg").hide();
		$(".player").mb_YTPlayer();
		if (/Android|webOS|iPhone|iPad|iPod|BlackBerry|IEMobile|Opera Mini/i.test(navigator.userAgent)) 
		{
			$("#wrapper_mbYTP_profile-bg-player").hide();
			$("#profile-bg").show();
		} 
```