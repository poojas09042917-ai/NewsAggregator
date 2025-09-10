import java.time.LocalDateTime; import java.util.ArrayList; import java.util.List;
import java.util.stream.Collectors;

// Subscriber class class Subscriber {
private String id; private String name; private String email;
private List<String> preferences; private String plan;
protected List<Article> deliveredArticles;

public Subscriber(String id, String name, String email, List<String> preferences, String plan) { this.id = id;
this.name = name; this.email = email;
this.preferences = preferences; this.plan = plan;
this.deliveredArticles = new ArrayList<>();
}

public String getId() { return id;
}

public String getPlan() { return plan;
}

public List<String> getPreferences() { return preferences;
}

public List<Article> getDeliveredArticles() { return deliveredArticles;
}

public void addDeliveredArticle(Article article) { this.deliveredArticles.add(article);
}

public String buildDigest() {
StringBuilder digest = new StringBuilder();
digest.append("Digest for ").append(name).append(" (").append(plan).append("):\n"); for (Article article : deliveredArticles) {
digest.append("- ").append(article.getTitle())
.append(" [").append(article.getCategory()).append("]\n");
}
return digest.toString();
}
 
}

// FreeSubscriber subclass
class FreeSubscriber extends Subscriber {
public FreeSubscriber(String id, String name, String email, List<String> preferences) { super(id, name, email, preferences, "Free");
}

@Override
public String buildDigest() {
StringBuilder digest = new StringBuilder();
digest.append("Free User Digest for ").append(getId()).append(":\n");
int limit = Math.min(3, getDeliveredArticles().size()); // Free users see max 3 articles for (int i = 0; i < limit; i++) {
Article article = getDeliveredArticles().get(i); digest.append("- ").append(article.getTitle())
.append(" [").append(article.getCategory()).append("]\n");
}
return digest.toString();
}
}

// PaidSubscriber subclass
class PaidSubscriber extends Subscriber {
public PaidSubscriber(String id, String name, String email, List<String> preferences) { super(id, name, email, preferences, "Paid");
}

@Override
public String buildDigest() {
StringBuilder digest = new StringBuilder();
digest.append("Premium Digest for ").append(getId()).append(":\n"); for (Article article : getDeliveredArticles()) {
digest.append("- ").append(article.getTitle())
.append(" [").append(article.getCategory()).append("] Published at: ")
.append(article.getPublishTime()).append("\n");
}
return digest.toString();
}
}

// Source class class Source {
private String sourceId; private String name; private String category; private double trustScore;
public Source(String sourceId, String name, String category, double trustScore) { this.sourceId = sourceId;
this.name = name; this.category = category; this.trustScore = trustScore;
}
 
public String getSourceId() { return sourceId;
}

public String getName() { return name;
}

public String getCategory() { return category;
}

public double getTrustScore() { return trustScore;
}
}

// Article class class Article {
private String articleId; private String title; private String category; private String publisher;
private LocalDateTime publishTime;

public Article(String articleId, String title, String category, String publisher, LocalDateTime publishTime)
{
this.articleId = articleId; this.title = title; this.category = category; this.publisher = publisher;
this.publishTime = publishTime;
}

public String getArticleId() { return articleId;
}

public String getTitle() { return title;
}
public String getCategory() { return category;
}

public String getPublisher() { return publisher;
}
public LocalDateTime getPublishTime() { return publishTime;
}
 
}

// NewsService class class NewsService {
private List<Source> sources; private List<Article> articles;

public NewsService() {
this.sources = new ArrayList<>(); this.articles = new ArrayList<>();
}

public void addSource(Source source) { sources.add(source);
}

public void addArticle(Article article) { articles.add(article);
}

// Filter by category
public List<Article> filter(String category) { return articles.stream()
.filter(a -> a.getCategory().equalsIgnoreCase(category))
.collect(Collectors.toList());
}

// Filter by time window
public List<Article> filter(LocalDateTime from, LocalDateTime to) { return articles.stream()
.filter(a -> !a.getPublishTime().isBefore(from) && !a.getPublishTime().isAfter(to))
.collect(Collectors.toList());
}

// Filter by keyword in title
public List<Article> filterByKeyword(String keyword) { return articles.stream()
.filter(a -> a.getTitle().toLowerCase().contains(keyword.toLowerCase()))
.collect(Collectors.toList());
}

// Build digest for a subscriber based on preferences public void buildDigest(Subscriber subscriber) {
List<Article> relevant = articles.stream()
.filter(a -> subscriber.getPreferences().contains(a.getCategory()))
.collect(Collectors.toList());
for (Article article : relevant) { subscriber.addDeliveredArticle(article);
}
}

// Report source trust scores public void reportSources() {
 
System.out.println("Source Trust Reports:"); for (Source s : sources) {
System.out.println("- " + s.getName() + " [" + s.getCategory() + "] Trust: " + s.getTrustScore());
}
}
}

// Main class
public class NewsAppMain {
public static void main(String[] args) { NewsService newsService = new NewsService();

// Add sources
newsService.addSource(new Source("S001", "TechDaily", "Tech", 4.5)); newsService.addSource(new Source("S002", "SportWatch", "Sports", 4.0));

// Add articles (simulated fetch)
newsService.addArticle(new	Article("A001",	"AI	Trends	2025",	"Tech",	"TechDaily", LocalDateTime.now().minusHours(2)));
newsService.addArticle(new Article("A002", "Football Finals Recap", "Sports", "SportWatch", LocalDateTime.now().minusDays(1)));
newsService.addArticle(new	Article("A003",	"New	Java	Features",	"Tech",	"TechDaily", LocalDateTime.now().minusHours(5)));
newsService.addArticle(new	Article("A004",	"Olympics	Updates",	"Sports",	"SportWatch", LocalDateTime.now().minusHours(3)));

// Create subscribers
List<String> techPref = new ArrayList<>(); techPref.add("Tech");

List<String> sportsPref = new ArrayList<>(); sportsPref.add("Sports");

List<String> bothPref = new ArrayList<>(); bothPref.add("Tech"); bothPref.add("Sports");

List<Subscriber> subscribers = new ArrayList<>();
subscribers.add(new FreeSubscriber("U001", "Alice", "alice@example.com", techPref)); subscribers.add(new PaidSubscriber("U002", "Bob", "bob@example.com", sportsPref)); subscribers.add(new PaidSubscriber("U003", "Charlie", "charlie@example.com", bothPref));

// Build digests
for (Subscriber sub : subscribers) { newsService.buildDigest(sub);
}

// Print digests
for (Subscriber sub : subscribers) { System.out.println(sub.buildDigest());
} // Print source reports newsService.reportSources()
}
}
