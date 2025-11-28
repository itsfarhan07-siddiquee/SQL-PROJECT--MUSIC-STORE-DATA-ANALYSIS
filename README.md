# SQL-PROJECT--MUSIC-STORE-DATA-ANALYSIS <br>
Q1:-Who is the senior most employee based on job title?
<br>
select *  from employee order by levels desc limit 1;
<br>
Q2:-Which countries have the most Invoices?
<br>
select billing_country,count(billing_country) as count from invoice group by billing_country order by count desc limit 1;
<br>
Q3:-What are top 3 values of total invoice?
<br>
select * from invoice order by total desc limit 3;
<br>
Q4:-Which city has the best customers? We would like to throw a promotional Music Festival in the city we made the most money. Write a query that returns one city that has the highest sum of invoice totals. Return both the city name & sum of all invoice totals
<br>
select billing_state,sum(total) from invoice group by billing_state order by sum(total) desc limit 5;
<br>
Q5:-Who is the best customer? The customer who has spent the most money will be declared the best customer. Write a query that returns the person who has spent the most money
<br>
select c.first_name,c.last_name,sum(i.total) from invoice i inner join customer c on i.customer_id=c.customer_id group by c.first_name,c.last_name order by sum(i.total) desc limit 1 ;
